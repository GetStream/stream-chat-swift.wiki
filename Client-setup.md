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

> ℹ️ How to setup a user you can find [here](https://github.com/GetStream/stream-chat-swift/wiki/User-setup).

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