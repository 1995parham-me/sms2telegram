# sms2telegram

<p align="center">
  <img src=".github/assets/banner.webp" alt="sms2telegram: a panda in a postal cap takes messages from a USB stick and sends them to a phone" width="880">
</p>

<p align="center">
  <a href="https://github.com/1995parham-me/sms2telegram/actions/workflows/test.yaml"><img src="https://img.shields.io/github/actions/workflow/status/1995parham-me/sms2telegram/test.yaml?branch=main&style=flat-square&label=ci" alt="ci"></a>
  <a href="https://github.com/1995parham-me/sms2telegram/releases"><img src="https://img.shields.io/github/v/release/1995parham-me/sms2telegram?style=flat-square&color=3b82f6" alt="release"></a>
  <a href="go.mod"><img src="https://img.shields.io/github/go-mod/go-version/1995parham-me/sms2telegram?style=flat-square&color=2dd4bf" alt="Go"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-f59e0b?style=flat-square" alt="license"></a>
  <a href="https://github.com/1995parham-me/sms2telegram"><img src="https://img.shields.io/github/stars/1995parham-me/sms2telegram?style=flat-square&color=a855f7" alt="stars"></a>
</p>

Put a SIM in a cheap 4G USB stick, put the stick in a Linux computer, and every SMS shows up in your Telegram a few seconds later: bank codes, notices, one-time passwords.

- 📨 **Nothing is lost**: a message counts as sent only when Telegram has accepted it.
- 👆 **Codes copy with one tap**, and senders get their names from your address book.
- 💬 **A web page** to read, search and send SMS, and to run USSD codes.
- 🤖 **An MCP server**, so an assistant can wait for a code or send a message, after a dry run and within a daily limit.
- 🚨 **Alerts by SMS** from Alertmanager, for when the internet is what broke.
- 💓 **It checks itself**: it can text its own number, to prove that SMS still arrive.

## 🚀 Quick start

You need a 4G stick of the `Stoneoim` kind. It is tested on the **D-Link DWR-910M**; [Supported dongles](docs/manual.md#supported-dongles) tells you how to recognise one.

1. Install it from the [releases](https://github.com/1995parham-me/sms2telegram/releases), or with Go:

   ```bash
   go install github.com/1995parham-me/sms2telegram/cmd/sms2telegram@latest
   ```

2. Check that it can read the stick. This sends nothing:

   ```bash
   sms2telegram list
   ```

3. Get a token from [@BotFather](https://t.me/BotFather), and set it with your chat id:

   ```bash
   export SMS2TELEGRAM_TELEGRAM__TOKEN=123456:ABC...
   export SMS2TELEGRAM_TELEGRAM__CHAT_ID=123456789
   ```

4. Try one pass, and then let it run:

   ```bash
   sms2telegram serve --once
   sms2telegram serve
   ```

> [!WARNING]
> Some addresses of the stick's API do things when you only open them: one is a factory reset. [Don't crawl it](docs/manual.md#a-warning-about-the-dongles-api).

## 🧩 How it works

```mermaid
flowchart LR
    sim[SIM in a<br>USB stick]:::hw <--> s[sms2telegram]:::core
    s --> tg[Telegram]:::out
    s <--> ui[web page]:::out
    s <--> mcp[assistant, MCP]:::out
    am[Alertmanager]:::hw --> s
    s --> prom[Prometheus]:::out
    classDef hw fill:#f59e0b,stroke:#b45309,color:#111
    classDef core fill:#0ea5e9,stroke:#0369a1,color:#fff
    classDef out fill:#6366f1,stroke:#4338ca,color:#fff
```

## 🧭 Commands

| Command | What it does |
| --- | --- |
| `sms2telegram serve` | forwards every new message; `--once` makes one pass |
| `sms2telegram list` | prints the inbox |
| `sms2telegram send --to +989121234567 "on my way"` | sends an SMS from the SIM |
| `sms2telegram hash-password` | makes a password hash for the web page |
| `sms2telegram mcp-token claude` | makes a token for an assistant |

`-c config.toml` reads a file; [`configs/config.example.toml`](configs/config.example.toml) has every key.

## 📚 The manual

| Subject | |
| --- | --- |
| How messages are read, kept in order and deleted | [How it works](docs/manual.md#how-it-works) |
| systemd, and every command | [Run](docs/manual.md#run) |
| Read and send in a browser | [Web UI](docs/manual.md#web-ui) |
| Connect an assistant | [MCP](docs/manual.md#mcp), [sending limits](docs/manual.md#sending-limits) |
| SMS when the internet is down | [Alertmanager fallback](docs/manual.md#alertmanager-fallback) |
| Heartbeat and metrics | [Knowing that SMS still arrive](docs/manual.md#knowing-that-sms-still-arrive) |
| Names from CardDAV | [Naming senders](docs/manual.md#naming-senders-from-an-address-book) |

## 🛠️ Development

```bash
just test
just lint
just snapshot   # a release build into dist/, with Docker
```

A `v*` tag makes a release: GoReleaser builds it in CI.

## 📄 License

[Apache-2.0](LICENSE). The illustration in the banner was made with an image model.
