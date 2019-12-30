Setup `Client` and Stream user in your `AppDelegate`:
```swift
import UIKit
import StreamChatCore

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        Client.config = .init(apiKey: "<#STREAM_API_KEY#>")
        Client.shared.set(user: User(id: "john-doe", name: "John Doe"),
                          token: "<#Token#>")
        return true
    }
}  
```