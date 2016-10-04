## Send message to selected conversation

```javascript
wire.app.repository.conversation.send_message('Hello World', wire.app.repository.conversation.active_conversation());
```

```javascript
var conversation = wire.app.repository.conversation.active_conversation();
var text = 'Hello World';
wire.app.repository.conversation.send_message('Hello World', conversation).then(function(gm) {
  console.log('You sent: ' + gm.text.content);
});
```
