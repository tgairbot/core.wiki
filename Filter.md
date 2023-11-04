# Filter

A universal object for filtering that supports callbacks and inline implementations.  

## Usage

Easy to use:

```typescript
import { filter, Polling, Methods, TgAirBot, UpdateHandler } from "@tgairbot/core";

const TOKEN = "YOUR_TOKEN";

const polling = new Polling(TOKEN);
const methods = new Methods(TOKEN);

polling.start().then();

UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    await filter(/\/start/, message, async (command) => {
        await methods.sendMessage({
            replyToMessageId: message.messageId,
            chatId: message.chat.id,
            text: "Hello world!!!",
        });
    });
});
```

Example for usage:

### String
```typescript
UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    filter("/start", message, async (text: string) => {
        await methods.sendMessage({
            replyToMessageId: message.messageId,
            chatId: message.chat.id,
            text: "Hello world!!!",
        });
    });
});

UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    const isMatch = filter("/start", message) as string | null;

    if (!isMatch) return;

    await methods.sendMessage({
        replyToMessageId: message.messageId,
        chatId: message.chat.id,
        text: "Hello world!!!",
    });
});
```

### Boolean
```typescript
UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    filter(message.text === '/start', message, async () => {
        await methods.sendMessage({
            replyToMessageId: message.messageId,
            chatId: message.chat.id,
            text: "Hello world!!!",
        });
    });
});

UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    const isMatch = filter(message.text === "/start", message) as boolean;

    if (!isMatch) return;

    await methods.sendMessage({
        replyToMessageId: message.messageId,
        chatId: message.chat.id,
        text: "Hello world!!!",
    });
});
```

### RegExp
```typescript
UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    await filter(/\/start/, message, async (command: RegExpMatchArray) => {
        await methods.sendMessage({
            replyToMessageId: message.messageId,
            chatId: message.chat.id,
            text: "Hello world!!!",
        });
    });
});

UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    const isMatch = filter(/\/start/, message) as RegExpMatchArray | null;

    if (!isMatch) return;

    await methods.sendMessage({
        replyToMessageId: message.messageId,
        chatId: message.chat.id,
        text: "Hello world!!!",
    });
});
```

### Function
```typescript
UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    await filter(async () => message.text === "/start", message, async (res) => {
        await methods.sendMessage({
            replyToMessageId: message.messageId,
            chatId: message.chat.id,
            text: "Hello world!!!",
        });
    });
});

UpdateHandler.onMessage(async (message: TgAirBot.Message) => {
    const isMatch = await filter(async () => message.text === "/start", message) as boolean;

    if (!isMatch) return;

    await methods.sendMessage({
        replyToMessageId: message.messageId,
        chatId: message.chat.id,
        text: "Hello world!!!",
    });
});
```
