# Methods

Methods are an abstraction over the [Telegram API](https://core.telegram.org/bots/api#available-methods) for managing bots. To use it, you do not need to run a pooling or webhook. All methods described in the Telegram documentation are available and use similar parameters in the cameo case and identical typing.

## Usage

Easy to use:

```typescript
import { Methods } from "@tgairbot/core";

const TOKEN = "YOUR_TOKEN";

const methods = new Methods(TOKEN);

methods
    .sendMessage({
        text: "Test message",
        chatId: 11111111,
    })
    .then((message) => {
        console.log(message);
    });
```
