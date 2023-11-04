# Bot

A combined object for launching a [Polling](https://github.com/tgairbot/core/wiki/Pooling) or [Webhook](https://github.com/tgairbot/core/wiki/Webhook) and an object of initialization [Methods](https://github.com/tgairbot/core/wiki/Methods).  

## Usage

Easy to use:

```typescript
import { Bot, UpdateHandler } from "@tgairbot/core";

const TOKEN = "YOUR_TOKEN";

const bot = new Bot(TOKEN);

UpdateHandler.onMessage(async (data: TgAirBot.Message) => {
    const message = await bot.methods.sendMessage({
        replyToMessageId: data.messageId,
        chatId: data.chat.id,
        text: "One handler",
    });
});
```