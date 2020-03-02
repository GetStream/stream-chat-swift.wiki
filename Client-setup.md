## Basic setup

Setup Stream API key for the `Client` in your `AppDelegate`.

```swift
import UIKit
import StreamChatCore

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        Client.config = .init(apiKey: "<#STREAM_API_KEY#>")
        return true
    }
}  
```

> ℹ️ You can find how to setup a user [here](https://github.com/GetStream/stream-chat-swift/wiki/User-setup).

## Connecting & Disconnecting
If you use our UI components, they handle the connection internally. They use lazy connection, so they'll only connect when you use them & they'll disconnect when they're disposed. You don't need to handle connection manually.

If you only use our Core SDK (`StreamChatCore`) it also handles it's connection internally, you don't need to connect or disconnect.

_[2.0 only]_ If you choose to use our Low-Level Client SDK (`StreamChatClient`) only, you'll need to manually connect & disconnect with:
```swift
Client.shared.connect()
```
and
```swift
Client.shared.disconnect()
```

## Additional Parameters

### 1. Enable logs
By default logs are disabled. 

You can enable it for requests and/or web socket events with different log levels (`.error`, `.debug`, .`info`).
```swift 
Client.config = .init(apiKey: "<#STREAM_API_KEY#>", logOptions: .info)
```
> ⚠️ Using `.info` and `.debug` levels for production builds are not recommended.

> ℹ️ More info about logging you can find [here](https://github.com/GetStream/stream-chat-swift/wiki/Logging). 

### 2. You can specify a custom Stream `BaseURL`
```swift 
let baseURL = BaseURL(customURL: URL(string: "https://some-special-url.com/")!)
Client.config = .init(apiKey: "<#STREAM_API_KEY#>", baseURL: baseURL)
```

### 3. Setup a custom dispatch queue for responses:
```swift 
Client.config = .init(apiKey: "<#STREAM_API_KEY#>", 
                      callbackQueue: .global(qos: .userInitiated))
```

### 4. App in the background behavior
By default `stayConnectedInBackground` is `true`. The `Client` will try to keep connection when the app went to background to avoid a multiple reconnections. For example, when a user needs temporary switch to another app.
```swift 
Client.config = .init(apiKey: "<#STREAM_API_KEY#>", 
                      stayConnectedInBackground: false)
```