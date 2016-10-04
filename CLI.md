## Send message to selected conversation

```javascript
wire.app.repository.conversation.send_message('Hello World', wire.app.repository.conversation.active_conversation());
```

```javascript
wire.app.repository.conversation.send_message('Hello World', wire.app.repository.conversation.active_conversation()).then(function(gm) {
  console.log('You sent: ' + gm.text.content);
});
```
