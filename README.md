XIDER sends commands from Telegram to Windows and macOS agents over MQTT and returns the results to chat.

[Русская версия](README.ru.md)

## Start

In the configured Telegram bot, select an enrolled device and request its status. The bot reports when the device does not reply.

## Requirements

You need a Telegram bot, an MQTT broker, and one agent per device. Running from source requires Python 3.11 or later. Access is scoped to a device and action.

## Limits

An agent needs an online device. Some actions require local OS permissions. Rollback requires a prior agent version. The offline tests do not establish compatibility with every OS version.

See [SECURITY.md](SECURITY.md) for transport and access details.
