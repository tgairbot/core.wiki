# Polling

Pulling is used to receive [updates from Telegram](https://core.telegram.org/bots/api#getupdates). The frequency is reduced to one request in three hundred milliseconds.

## Usage

Easy to use:

```typescript
import { Polling } from "@tgairbot/core";

const TOKEN = "YOUR_TOKEN";

const polling = new Polling(TOKEN, { /* ...polling options */ });

polling.start().then();
```

## Polling options

| Field              | Required | Type            | Default     | Description                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------ | -------- | --------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **limit**          | False    | Number          | `undefined` | Limits the number of updates to be retrieved. Values between 1-100 are accepted. Defaults to 100.                                                                                                                                                                                                                                                                                         |
| **timeout**        | False    | Number          | `undefined` | Timeout in seconds for long polling. Defaults to 0, i.e. usual short polling. Should be positive, short polling should be used for testing purposes only.                                                                                                                                                                                                                                 |
| **allowedUpdates** | False    | Array of string | `undefined` | A JSON-serialized list of the update types you want your bot to receive. For example, specify ["message", "edited_channel_post", "callback_query"] to only receive updates of these types. See Update for a complete list of available update types. Specify an empty list to receive all update types except chat_member (default). If not specified, the previous setting will be used. |
| **interval**       | False    | Number          | `300`       | Timeout in milliseconds for send [getUpdates](https://core.telegram.org/bots/api#getupdates) request.                                                                                                                                                                                                                                                                                     |
| **log**            | False    | Boolean         | `false`     | Logging gets current updates.                                                                                                                                                                                                                                                                                                                                                             |
