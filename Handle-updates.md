# Handle updates

You can receive Telegram updates using UpdateHandler.

Note: To receive the update, [Pooling](https://github.com/tgairbot/core/wiki/Pooling) or [Webhook](https://github.com/tgairbot/core/wiki/Webhook) must be previously launched.

## Usage

Easy to use:

```typescript
import { Polling, UpdateHandler } from "@tgairbot/core";

const TOKEN = "YOUR_TOKEN";

const polling = new Polling(TOKEN, { /* ...polling options */ });

polling.start().then();

UpdateHandler.onMessage(message => {
    /* handle callback */
})
```

Example for usage:
```typescript
UpdateHandler.onUpdates((update: TgAirBot.Update) => {
    /* handle all updates */
});

UpdateHandler.onMessage((message: TgAirBot.Message) => {
    /* handle message */
});

UpdateHandler.onEditedMessage((editedMessage: TgAirBot.Message) => {
    /* handle edited message */
});

UpdateHandler.onChannelPost((channelPost: TgAirBot.Message) => {
    /* handle channel post */
});

UpdateHandler.editedChannelPost((editedChannelPost: TgAirBot.Message) => {
    /* handle edited channel post */
});

UpdateHandler.onPoll((poll: TgAirBot.Poll) => {
    /* handle poll */
});

UpdateHandler.onPollAnswer((poll: TgAirBot.PollAnswer) => {
    /* handle poll answer */
});

UpdateHandler.onPreCheckoutQuery((preCheckoutQuery: TgAirBot.PreCheckoutQuery) => {
    /* handle pre checkout query */
});

UpdateHandler.onShippingQuery((shippingQuery: TgAirBot.ShippingQuery) => {
    /* handle shipping query */
});

UpdateHandler.onCallbackQuery((callbackQuery: TgAirBot.CallbackQuery) => {
    /* handle callback query */
});

UpdateHandler.onMyChatMember((chatMemberUpdated: TgAirBot.ChatMemberUpdated) => {
    /* handle chat member updated */
});

UpdateHandler.onChatMember((chatMemberUpdated: TgAirBot.ChatMemberUpdated) => {
    /* handle chat member updated */
});

UpdateHandler.onChatJoinRequest((chatJoinRequest: TgAirBot.ChatJoinRequest) => {
    /* handle chat join request */
});

UpdateHandler.onInlineQuery((inlineQuery: TgAirBot.InlineQuery) => {
    /* handle inline query */
});

UpdateHandler.onChosenInlineResult((chosenInlineResult: TgAirBot.ChosenInlineResult) => {
    /* handle chosen inline result */
});
```
