# Webhook

The webhook is used to get [updates from Telegram](https://core.telegram.org/bots/api#getting-updates). Telegram sends updates to our server based on the advertised domain.

## Usage

Easy to use:

```typescript
import { Webhook } from "@tgairbot/core";

const TOKEN = "YOUR_TOKEN";

const webhook = new Webhook(TOKEN, {
  domain: "example.com",
  /* any webhook options */
});

webhook.start().then();
```

## Webhook options

| Field                  | Required | Type            | Default     | Description                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------- | -------- | --------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **domain**             | True     | String          | -           | HTTPS URL to send updates to.                                                                                                                                                                                                                                                                                                                                                             |
| **ipAddress**          | False    | String          | `undefined` | The fixed IP address which will be used to send webhook requests instead of the IP address resolved through DNS.                                                                                                                                                                                                                                                                          |
| **port**               | False    | Number          | `undefined` | Port for start your server.                                                                                                                                                                                                                                                                                                                                                               |
| **allowedUpdates**     | False    | Array of string | `undefined` | A JSON-serialized list of the update types you want your bot to receive. For example, specify ["message", "edited_channel_post", "callback_query"] to only receive updates of these types. See Update for a complete list of available update types. Specify an empty list to receive all update types except chat_member (default). If not specified, the previous setting will be used. |
| **maxConnections**     | False    | Number          | `40`        | The maximum allowed number of simultaneous HTTPS connections to the webhook for update delivery, 1-100. Defaults to 40. Use lower values to limit the load on your bot's server, and higher values to increase your bot's throughput.                                                                                                                                                     |
| **dropPendingUpdates** | False    | Boolean         | `undefined` | Pass True to drop all pending updates.                                                                                                                                                                                                                                                                                                                                                    |
| **secretToken**        | False    | String          | `undefined` | A secret token to be sent in a header “X-Telegram-Bot-Api-Secret-Token” in every webhook request, 1-256 characters. Only characters A-Z, a-z, 0-9, \_ and - are allowed. The header is useful to ensure that the request comes from a webhook set by you.                                                                                                                                 |
| **log**                | False    | Boolean         | `false`     | Logging gets current updates.                                                                                                                                                                                                                                                                                                                                                             |
