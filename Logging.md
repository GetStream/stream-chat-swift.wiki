By default logs are disabled. 

You can enable it for requests and/or web socket events with different log levels (`.error`, `.debug`, .`info`).
```swift 
Client.config = .init(apiKey: "<#STREAM_API_KEY#>", logOptions: .info)
```
> ⚠️ Using `.info` and `.debug` levels for production builds are not recommended.

## Options

- 🐴 for REST requests:
  - `.requestsError` — _errors only_
  - `.requests` — _for debugging_
  - `.requestsInfo` — _all logs_
- 🦄 for web socket events: 
  - `.webSocketError`
  - `.webSocket`
  - `.webSocketInfo`
- 🗞 for notifications:
  - `.notificationsError`
  - `.notifications`
- 💽 for a database (_in development_): 
  - `.databaseError`
  - `.database`
  - `.databaseInfo`
- for all error logs: `.error`
- for all debugging logs: `.debug`
- full logs: `.info`
