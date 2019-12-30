By default logs are disabled. 

You can enable it for requests and/or websocket events with different log levels (`.error`, `.debug`, .`info`).
```swift 
Client.config = .init(apiKey: "<#STREAM_API_KEY#>", logOptions: .info)
```
> ⚠️ Using `.info` and `.debug` levels for production builds are not recommended.

## Options

- 🐴 for REST requests:
  - `.requestsError` — _errors only_
  - `.requests` — _for debugging_
  - `.requestsInfo` — _all logs with JSON's_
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

### Examples:
* Only errors:
```swift 
Client.config = .init(apiKey: "<#STREAM_API_KEY#>", logOptions: .error)
```
* Full websocket events (with JSON's) and debug requests logs:
```swift 
Client.config = .init(apiKey: "<#STREAM_API_KEY#>",
                      logOptions: [.requests, .webSocketInfo])
```
* Only requests logs with JSON's:
```swift
Client.config = .init(apiKey: "<#STREAM_API_KEY#>", logOptions: .requestsInfo)
```

## Custom log function
You can replace the logging function with a custom one instead of print to the console.
```swift
ClientLogger.logger = { icon, dateTime, message in
    CustomLogger.log("\(icon) [\(dateTime)] \(message)")
}
```