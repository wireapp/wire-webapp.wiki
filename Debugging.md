You can enable debug logs on https://app.wire.com/, if you enter `wire.app.enable_debugging()` in your Browser's console.

## Connection

### Check if WebSocket is connected

```javascript
wire.app.service.web_socket.socket.readyState
```
- **0** — connection not yet established
- **1** — conncetion established
- **2** — in closing handshake
- **3** — connection closed or could not open