# ChatGPT Telegram Bot

<img src="assets/logo-3071751.jpg" alt="" width="96" align="right">

A Telegram bot that chats with large language models (OpenAI GPT by default, or any OpenAI-compatible endpoint such as Groq, Gemini or Claude through a proxy). Supports group chats, per-user settings, long-text splitting and file uploads.

## Configuration

Copy `.env.example` to `.env` and fill in at least:

| Variable | What it is |
|---|---|
| `BOT_TOKEN` | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `API` | API key for the model provider |
| `API_URL` | Chat completions endpoint (default `https://api.openai.com/v1/chat/completions`) |
| `GPT_ENGINE` | Model name (default `gpt-4o`) |
| `ADMIN_LIST`, `GROUP_LIST` | Optional: who may administer the bot, which groups it serves |

Never commit `.env`; it's gitignored. For the `docker-compose-uni-api.yml` setup, set `UNI_API_KEY` to the key from your uni-api `api.yaml`.

## Run locally

```bash
pip install -r requirements.txt
python bot.py
```

## fly.io Remote Deployment

Official documentation: https://fly.io/docs/

Use Docker image to deploy fly.io application

```bash
flyctl launch --image yym68686/chatgpt:latest
```

Enter the name of the application when prompted, and select No for initializing Postgresql or Redis.

Follow the prompts to deploy. A secondary domain name will be provided in the official control panel, which can be used to access the service.

Set environment variables

```bash
flyctl secrets set BOT_TOKEN=bottoken
flyctl secrets set API=
# optional
flyctl secrets set WEB_HOOK=https://flyio-app-name.fly.dev/
flyctl secrets set NICK=javis
```

View all environment variables

```bash
flyctl secrets list
```

Remove environment variables

```bash
flyctl secrets unset MY_SECRET DATABASE_URL
```

ssh to fly.io container

```bash
flyctl ssh issue --agent
# ssh connection
flyctl ssh establish
```

Check whether the webhook URL is correct

```bash
https://api.telegram.org/bot<token>/getWebhookInfo
```

## Docker Local Deployment

Start the container

```bash
docker run -p 80:8080 --name chatbot -dit \
    -e BOT_TOKEN=your_telegram_bot_token \
    -e API= \
    -e API_URL= \
    -v ./user_configs:/home/user_configs \
    yym68686/chatgpt:latest
```

## Credits

Based on [yym68686/ChatGPT-Telegram-Bot](https://github.com/yym68686/ChatGPT-Telegram-Bot), which also publishes the `yym68686/chatgpt` and `yym68686/uni-api` Docker images used above. See `LICENSE`.
