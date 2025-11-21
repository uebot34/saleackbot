# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project overview

This repository contains a Telegram shop bot for selling access "lots" (each lot is a bundle of login credentials) with:
- Telegram UI for users and admins (`bot.py`)
- SQLite-backed persistence (`database/database.py`)
- Crypto payments via CryptoBot and manual RUB payments with admin confirmation
- A purchase queue so users can pay for empty lots and receive credentials later
- A TikTok-based gift campaign system with admin moderation
- Standalone test scripts for the delivery and queue logic

## Environment and setup

- Python project, single-process async bot using `python-telegram-bot==20.7` (see `requirements.txt`).
- Local development expects a `.env` file in the project root; key variables (see `README.md` and `RAILWAY_DEPLOY.md` for details):
  - `BOT_TOKEN` – Telegram bot token (required)
  - `ADMIN_USERNAME` – admin telegram username (without `@`)
  - `ADMIN_USER_ID` – optional numeric admin id; can be auto-populated via `/make_me_admin`
  - `CRYPTO_BOT_TOKEN`, `CRYPTO_ASSET` – CryptoBot integration
  - `USDT_TO_RUB_RATE`, `RUB_PAYMENT_CONTACT` – manual RUB payment flow
  - `BOT_USERNAME`, `DELIVERY_TEMPLATE` – gift system and delivery message customization
- Primary entry point for local and deployed runs is `bot.py`.

## Common commands

All commands assume the working directory is the repo root.

### Installation

```bash
pip install -r requirements.txt
```

### Run the bot locally

```bash
python bot.py
```

On macOS where Python 3 is configured as `python3`:

```bash
python3 bot.py
```

### Quick health / syntax checks

Basic syntax check for the main bot file (used in `TESTING.md`):

```bash
python3 -m py_compile bot.py
```

### Test scripts

There is no test framework like `pytest`; instead, use the provided scripts.

Account delivery invariants (uniqueness, atomicity, exhaustion handling):

```bash
python3 test_account_delivery.py
```

Queue system invariants (queue persistence and fulfillment semantics):

```bash
python3 test_queue_system.py
```

Both scripts create and delete their own temporary SQLite databases (`test_accounts.db`, `test_queue.db`).

## High-level architecture

### 1. Telegram entrypoint and handlers (`bot.py`)

- Uses `Application.builder().token(BOT_TOKEN).build()` from `python-telegram-bot` v20 and runs via `application.run_polling(allowed_updates=Update.ALL_TYPES)`.
- All user interaction flows originate here:
  - Main menu keyboard: `get_main_keyboard(is_admin)` builds different layouts based on `_is_admin`.
  - Text routing: `handle_text` is the central dispatcher for button labels and admin input states.
  - Inline callbacks: `button_callback` routes `callback_data` prefixes (`view_lot_`, `buy_crypto_`, `buy_rub_`, `check_`, `finish_adding_`, `finish_refill_`, `gift_request_`, `approve_gift_`, `reject_gift_`, etc.).
  - Command handlers: `/start`, `/help`, `/whoami`, `/make_me_admin`, `/test_purchase`, `/setgift` each call into specific helper functions.
- Bot state is tracked using:
  - `context.user_data` – per-user state for multi-step admin flows (creating a lot, refilling, confirming RUB payments, configuring gifts, submitting gift links).
  - `context.bot_data` – shared state for payment and queue metadata, e.g. `payment_{user_id}_{account_id}` and `rub_order_{user_id}_{account_id}`.

Key flows implemented in `bot.py`:

- **Lot browsing and purchase**
  - `show_accounts` queries `Database.get_available_accounts`, computes available credentials (`count_available_credentials`) and queue size (`get_queue_size`), and renders a single Markdown summary with buttons to view individual lots.
  - `button_callback` → `view_lot_*` shows a single lot summary and attaches `get_account_keyboard` (buy via CryptoBot, buy in RUB, go back).

- **Admin lot management**
  - Create lots: `add_account` handles the `"➕ Добавить лот"` flow – first captures `name|price`, then subsequent messages are credentials for the new lot.
  - Refill lots: `add_logs_to_existing_lot` handles `"🔄 Пополнить лот"`, prompts for lot id, then accepts credentials.
  - Both flows call `Database.add_credential` and then `process_purchase_queue` to automatically fulfill any waiting queue entries.
  - Finish via `finish_adding_logs`, which calculates final counts and sends a completion summary (creation vs refill mode).
  - Price updates: `update_price` parses `ID|new_price` and calls `Database.update_account_price`.
  - Deletion: `delete_account` deletes a lot by numeric id.
  - Statistics: `show_statistics` aggregates `Database.get_all_lots_statistics()` for overall and per-lot metrics.

- **Payment handling (Crypto and RUB)**
  - Crypto purchases:
    - `handle_crypto_purchase` is called from `button_callback` (`buy_crypto_*`).
    - When the lot has available credentials, it creates a CryptoBot invoice via `create_crypto_invoice`, stores invoice metadata in `bot_data`, and shows an inline keyboard with "Оплатить" and "Проверить оплату".
    - For empty lots, it still creates an invoice but also enqueues the user in `purchase_queue` with `payment_status='pending'` and shows an "ОЧЕРЕДЬ"-oriented message.
  - Payment status checks:
    - `check_payment_status` uses `CryptoBot.get_invoice_status` to query CryptoBot and, if `status == 'paid'`, attempts `Database.mark_account_sold`.
    - If a credential is available, it sends a delivery message (using `render_delivery_message`) and possibly triggers `notify_admin_about_depletion`.
    - If no credentials are available, it updates or creates a `purchase_queue` entry and customizes the UI to show that the user is waiting in queue.
  - RUB purchases:
    - `handle_rub_purchase` builds a message with RUB pricing (`USDT_TO_RUB_RATE`) and instructions to contact `RUB_PAYMENT_CONTACT`.
    - For empty lots it immediately enqueues a `purchase_queue` entry with `payment_status='pending'` and informs the user that they are in queue.
    - Admin confirmation is done through `confirm_rub_payment`, which looks up corresponding order metadata in `bot_data`, optionally syncs with `purchase_queue`, and calls `Database.mark_account_sold`.

- **Queue-aware depletion notifications**
  - `notify_admin_about_depletion` and `process_purchase_queue` provide higher-level coordination:
    - `notify_admin_about_depletion` composes a Markdown notification (different text whether there is an actual queue) and DM’s `ADMIN_USER_ID`.
    - `process_purchase_queue` is invoked after refills and on some admin operations to automatically walk the queue and issue credentials in priority order.

- **Gift / promotion system (TikTok)**
  - User-facing entry: `handle_gift_request` reacts to `"🎁 Получить подарок"`, sends a picture+instructions if `pic/1.jpeg` exists, and enters a state where the next text message is treated as a list of TikTok links.
  - Validates at least 10 TikTok URLs, writes to `gift_requests` via `Database.create_gift_request`, and notifies admins.
  - Admin tools:
    - `show_gift_requests` lists pending requests with inline buttons per request.
    - `handle_gift_request_review` shows request details and offers Approve/Reject.
    - `process_gift_request_decision` writes status via `Database.process_gift_request`, sends or withholds gifts, and notifies users.
  - Gift content management:
    - `/setgift` → `set_gift` and `handle_gift_setup` store a single active gift in `gifts` via `Database.save_gift`.
    - `send_gift_to_user` reads the latest gift and uses the appropriate Telegram send API depending on stored `gift_type`.

- **Error and webhook handling**
  - `error_handler` is registered as a global error handler to log and send a generic error message to the user.
  - `handle_webhook` is an optional path that expects raw JSON in the message text (used as a simplified CryptoBot webhook handler), verifying signatures via `CryptoBot.verify_webhook` and then calling `Database.mark_account_sold`.

### 2. Persistence layer (`database/database.py`)

All business state (lots, credentials, orders, gift requests, gifts, and purchase queue) is encapsulated in the `Database` class using SQLite.

Core tables (see `init_db`):
- `accounts` – one row per lot: `id`, `details` (lot name/description), `price` (USDT), `available` (boolean flag).
- `credentials` – rows of login details for each lot: `account_id`, `details`, `sold`, `sold_at`, `sold_to`.
- `orders` – completed sales: `user_id`, `account_id`, `credential_id`, `price`, `timestamp`.
- `gift_requests` – TikTok gift campaign submissions and moderation metadata.
- `gifts` – the currently configured gift (one active record; previous are deleted on save).
- `purchase_queue` – queue of users waiting for credentials when a lot is empty, for both crypto and RUB purchases.

Important invariants and helpers:

- Credential issuance is **transactional and FIFO**:
  - `pop_next_credential` and `mark_account_sold` both start `BEGIN IMMEDIATE`, select the lowest `id` unsold credential for a lot, mark it sold, and optionally mark `accounts.available = FALSE` if no credentials remain.
  - `mark_account_sold` also records an `orders` row and returns `(success, details, accounts_depleted)` which higher layers use to drive notifications.
- Lot statistics:
  - `get_lot_statistics` computes total, sold, available, and revenue per lot.
  - `get_all_lots_statistics` iterates all lot ids to build a structured summary; `bot.py` uses this for the admin statistics UI.
- Gift tables:
  - `create_gift_request`, `get_pending_gift_requests`, `get_gift_request`, `process_gift_request` support the moderation workflows.
  - `save_gift`, `get_current_gift` implement a simple "single active gift" store; saving a new gift deletes existing ones.
- Purchase queue:
  - `add_to_purchase_queue`: inserts a pending or paid queue entry with user, lot, payment type (`crypto`/`rub`), original prices, invoice id, and status.
  - `get_queue_size`: counts all `pending` and `paid` entries for a lot (used in user and admin UIs).
  - `process_queue_for_lot`: returns a list of queue entries to process given how many unsold credentials exist, ordering by `(paid first, then created_at)`.
  - `mark_queue_entry_fulfilled`, `update_queue_payment_status` are called from higher-level flows to keep queue state in sync with actual sales.

### 3. Payment integration helper (`payments/cryptobot.py`)

- `CryptoBot` wraps:
  - HMAC-based webhook signature verification (`verify_webhook`) using a SHA-256 hash of the API token as symmetric key.
  - Async HTTP helpers `get_invoice_status` and `confirm_payment` using `aiohttp` with a `certifi`-backed SSL context.
- `bot.py` primarily uses `get_invoice_status` and `verify_webhook`; invoice creation itself is implemented directly in `create_crypto_invoice`.

### 4. Testing utilities

- `test_account_delivery.py`:
  - Exercises `Database.add_account`, `add_credential`, `mark_account_sold`, `get_lot_statistics`, and `count_available_credentials` against a temporary database.
  - Asserts key invariants via log output: each of 5 users receives a unique credential, the lot becomes unavailable once exhausted, and further sales fail when no credentials remain.

- `test_queue_system.py`:
  - Builds a fresh `test_queue.db`, creates a lot, enqueues paid crypto and RUB buyers, adds credentials, then:
    - Ensures queued entries are returned in the correct order by `process_queue_for_lot`.
    - Simulates sales and checks `mark_queue_entry_fulfilled` and `get_queue_size` produce expected final state.
  - Also covers the case of adding a queued buyer after the lot is already empty.

## Warp-specific guidance

- When implementing new flows, prefer to:
  - Add or extend methods in `Database` rather than issuing raw SQL directly from `bot.py`.
  - Reuse the existing queue semantics (`purchase_queue`) for any scenario where purchases may happen while lots are empty.
- When editing payment flows (CryptoBot or RUB):
  - Keep the contract that **credential issuance always goes through** `Database.mark_account_sold`.
  - Preserve the logic that updates `purchase_queue` and calls `notify_admin_about_depletion` when lots reach zero credentials.
- For new admin/user commands:
  - Integrate with the existing router pattern: add a `CommandHandler` in `main()`, or branch on text/callback prefixes in `handle_text` / `button_callback`.
  - When multi-step input is required, store minimal, explicit flags in `context.user_data` and clean them up when the flow completes.
- For schema changes:
  - Update the `init_db` logic in `Database` and ensure both test scripts (`test_account_delivery.py`, `test_queue_system.py`) still run successfully, adjusting them if new constraints must be exercised.
