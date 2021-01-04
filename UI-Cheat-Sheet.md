
This cheat sheet provides additional information on how to use `StreamChatUI` SDK. It offers rich code snippets, detailed explanations, and commentary on the provided solutions.

#### Summary 

TBD

---

Didn't find what you were looking for? Open an [issue in our repo](https://github.com/GetStream/stream-chat-swift/issues) and suggest a new topic!

---

## Setup

### Integrating with `StreamChat`
`StreamChat` is the backbone powering the `StreamChatUI`. UI SDK offers flexible components able to display data provided by `StreamChat`.

In short, using `StreamChatUI` can be summarized as: create the UI component, inject the necessary `StreamChat` controller and use it. Below we will look at examples of displaying a list of chats (channels) and a single chat (channel) in detail.

#### Displaying the list of Channels
Displaying the list of Channels a user belongs to can be summarized in 5 steps:
- Create the `ChatClient` instance (outlined [here](https://github.com/GetStream/stream-chat-swift/wiki/Cheat-Sheet#creating-a-new-instance-of-chat-client))
- Set your user to login (outlined [here](https://github.com/GetStream/stream-chat-swift/wiki/Cheat-Sheet#setting-the-current-user))
- Create the `ChatChannelListVC`:
```swift
let channelList = ChatChannelListVC<DefaultExtraData>()
```
> For explanation about what `DefaultExtraData` is, check [here](https://github.com/GetStream/stream-chat-swift/wiki/Cheat-Sheet#working-with-extra-data)
- Pass a `ChatChannelListController` instance to `channelList`:
```swift
let channelListController = chatClient
    .channelListController(
        query: ChannelListQuery(
            filter: .containMembers(
                userIds: [chatClient.currentUserId]
            )
        )
    )
channelList.controller = channelListController
```
- Embed the `channelList` into a `UINavigationController` and present:
```swift
let navigationController = UINavigationController(rootViewController: channelList)
// Your logic for presenting `navigationController`, for example:
UIView.transition(with: view.window!,
                  duration: 0.5,
                  options: .transitionFlipFromLeft,
                  animations: {
                    self.view.window?.rootViewController = navigation
                  })
```
> Using a `UINavigationController` is not required but strongly recommended. If you don't want to use a Navigation Controller, you'd need to subcass `ChatChannelListRouter`, override `func openChat` and implement your logic for showing the chat. This is explained [here](link-to-UIConfig-part).

`ChatChannelListController` will take care of opening individual channels from this point.

To reiterate, the process is similar for nearly all UI components `StreamChatUI` SDK provides: create the component, inject the necessary `StreamChat` controller and use it.

#### Displaying a single chat (Channel)
If we want to display a single chat, we can do so as:
- Create the `ChatClient` instance (outlined [here](https://github.com/GetStream/stream-chat-swift/wiki/Cheat-Sheet#creating-a-new-instance-of-chat-client))
- Set your user to login (outlined [here](https://github.com/GetStream/stream-chat-swift/wiki/Cheat-Sheet#setting-the-current-user))
- Create the `ChatChannelVC` instance:
```swift
let chatChannelVC = ChatChannelVC<DefaultExtraData>()
```
> For explanation about what `DefaultExtraData` is, check [here](https://github.com/GetStream/stream-chat-swift/wiki/Cheat-Sheet#working-with-extra-data)
- Pass a `ChatChannelController` instance to `chatChannelVC`:
```swift
let channelController = chatClient.channelController(for: .init(type: .messaging, id: "general"))
chatChannelVC.channelController = channelController
```
> If the passed Channel does not exist on backend, it will be created after VC is presented.
- Present `chatChannelVC`:
```swift
// Your logic for presenting `chatChannelVC`, for example:
show(chatChannelVC, sender: self)
```


## Customizing views

### Changing Main Color

If suitable, UI elements respect `UIView.tintColor` as the main (brand) color. The current `tintColor` depends on the tint color of the view hierarchy the UI element is presented on.

For example, by changing the tint color of the `UIWindow` of the app, you can easily modify the brand color of the whole chat UI:

```swift
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let scene = scene as? UIWindowScene else { return }
        scene.windows.forEach { $0.tintColor = .systemPink }
    }
}
```

| default `tintColor`  | `tintColor = .systemPink` |
| ------------- | ------------- |
| ![Chat UI with default tint color](blue-tint.png)  | ![Chat UI with pink tint color](pink-tint.png)  |

### Changing Appearance

`StreamChatUI` offers a simple way of customizing the default appearance of almost every UI element using the `DefaultAppearance` protocol. Elements conforming to this protocol expose the `defaultAppearance` property which allows adding custom appearance rules.

For example, this is the default appearance of the list of channels:

![Channel list default appearance](default-appearance-1.png)

We can easily change the appearance of the channel list items using the `defaultAppearance` API:
```swift
var uiConfig = UIConfig<DefaultExtraData>.default
uiConfig.channelList.channelListItemView.defaultAppearance.addRule {
    $0.backgroundColor = UIColor.yellow.withAlphaComponent(0.2)
    $0.titleLabel.textColor = .darkGray
}
```

![Channel list adjusted appearance](default-appearance-2.png)

The unread count indicator now seems quite off. We can change its color, too:
```swift
uiConfig.channelList.channelListItemSubviews.unreadCountView.defaultAppearance.addRule {
    $0.backgroundColor = .darkGray
}
```

![Channel list adjusted appearance](default-appearance-3.png)


### Changing Layout
_Subclassing + UIConfig injecting_

Bla bla bla
Now we need to inject our new class into UIConfig.

### Injecting Custom Subclass
_Very similar to the above_



