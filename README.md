# Car Sharing Telegram Bot

A Telegram bot for car rental, built with the [pyTelegramBotAPI](https://github.com/eternnoir/pyTelegramBotAPI) library.
Created as part of a practical assignment at university.

## Features

- [Browse available cars]
- [Rent a car / manage a rental]
- [Other features, e.g. payment, history, admin tools]

> Replace the list above with the actual commands and flows implemented in the bot.

## Tech Stack

- Python 3.x
- [pyTelegramBotAPI](https://pypi.org/project/pyTelegramBotAPI/)
- [Database / storage, if any]

## Getting Started

### Prerequisites

- Python 3.8+
- A Telegram account to create a bot via [@BotFather](https://t.me/BotFather)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/piskunqa/car-sharing-Telegram-bot.git
   cd car-sharing-Telegram-bot
   ```

2. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Configuration

1. Get a bot token from [@BotFather](https://t.me/BotFather).
2. Rename `tokens_template.py` to `tokens.py`.
3. Paste your token(s) into `tokens.py`.

> Never commit `tokens.py` to version control. Make sure it is listed in `.gitignore`.

### Running

```bash
python main.py
```

## Usage

Open your bot in Telegram and send `/start`.

| Command  | Description                |
|----------|----------------------------|
| `/start` | [Start the bot]            |
| `/help`  | [Show available commands]  |

## Project Structure

```
.
├── main.py              # Entry point
├── tokens_template.py   # Template for API tokens
├── requirements.txt     # Python dependencies
└── ...
```

## License

Distributed under the MIT License. See `LICENSE` for details.

https://github.com/user-attachments/assets/5d647666-e6b1-4b3e-bced-7fe6915b7a0e

