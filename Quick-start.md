## Client Setup
Setup `Client` and Stream user in your `AppDelegate`:
```swift
import UIKit
import StreamChatCore

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Setup Stream Chat Client.
        Client.config = .init(apiKey: "<#Stream_API_Key#>")
        // Setup a Stream user.
        Client.shared.set(user: User(id: "john-doe", name: "John Doe"),
                          token: "<#Token#>")
        return true
    }
}  
```
> ℹ️ More info about `Client` setup you can find [here](https://github.com/GetStream/stream-chat-swift/wiki/Client-setup).

> ℹ️ More info about `User` setup you can find [here](https://github.com/GetStream/stream-chat-swift/wiki/User-setup).

## Channels

You can use `ChannelsViewController` with Storyboards or in code.

### 1. Using a Storyboard

Change your `ViewController` custom class in your Storyboard to `ChannelsViewController`. Wrap your `ViewController` with `UINavigationController` for easier navigation to a screen with messages of a selected channel.

For example, here is the setup of a `ChannelsViewController` from the `UINavigationController` root view controller of the window app filtered by the current user.

```swift
import UIKit
import StreamChatCore
import StreamChat

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    
    var window: UIWindow?
    
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let _ = (scene as? UIWindowScene) else { return }
        
        // Find a UINavigationController from the window root view controller.
        if let navigationController = window?.rootViewController as? UINavigationController,
            // Get a ChannelsViewController from the navigation controller.
            let channelsViewController = navigationController.viewControllers.first as? ChannelsViewController {
            // Filter channels by the current user.
            channelsViewController.channelsPresenter = ChannelsPresenter(filter: .key("members", .in([User.current!.id])))
        }
    }
}
```

### 2. Using code

```swift
import UIKit
import StreamChatCore
import StreamChat

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    
    var window: UIWindow?
    
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let scene = scene as? UIWindowScene else { return }
        
        // Create a ChannelsViewController.
        let channelsViewController = ChannelsViewController()
        // Filter channels by the current user.
        channelsViewController.channelsPresenter = ChannelsPresenter(filter: .key("members", .in([User.current!.id])))
        
        let window = UIWindow(windowScene: scene)
        window.rootViewController = UINavigationController(rootViewController: channelsViewController)
        self.window = window
        window.makeKeyAndVisible()
    }
}
```

## Messages

You can use `ChatViewController` with Storyboards or in code.

### 1. Using a Storyboard

Change your `ViewController` custom class in your Storyboard to `ChatViewController`.

For example, here is the setup of a `ChatViewController` from the root view controller of the window app.

```swift
import UIKit
import StreamChatCore
import StreamChat

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    
    var window: UIWindow?
    
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let _ = (scene as? UIWindowScene) else { return }
        
        // Get a ChatViewController from the root view controller.
        if let chatViewController = window?.rootViewController as? ChatViewController {
            // Set a channel presenter for the chat.
            let channel = Channel(type: .messaging, id: "general")
            chatViewController.channelPresenter = ChannelPresenter(channel: channel)
        }
    }
}
```

### 2. Using code

```swift
import UIKit
import StreamChatCore
import StreamChat

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    
    var window: UIWindow?
    
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let scene = scene as? UIWindowScene else { return }
        
        // Create a ChatViewController.
        let chatViewController = ChatViewController()
        let channel = Channel(type: .messaging, id: "general")
        chatViewController.channelPresenter = ChannelPresenter(channel: channel)
        
        let window = UIWindow(windowScene: scene)
        window.rootViewController = chatViewController
        self.window = window
        window.makeKeyAndVisible()
    }
}
```
