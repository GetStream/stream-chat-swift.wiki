### All you need to know about StreamChat iOS SDK in 10 simple bullet points:

1. **The SDK consists of two separate frameworks:** 

- `StreamChat` is the low-level client that provides the main chat functionality including offline storage and optimistic updates. You can use it directly in case you want to build your own UI layer for the chat.

- `StreamChatUI` is the `UIKit` and `SwiftUI` framework that provides the complete set of reusable and customizable UI components for the common chat experience in iOS apps. It uses `StreamChat` under the hood. Unless your UI is completely different from the common industry standard, you should be able to customize the built-in components to match your needs.

2. **The `StreamChat` framework has a very simple structure and consists mainly of just three types of components:**

- `ChatClient` is the center point of the SDK. It represents the Stream Chat. For the absolute majority of the use cases, you will need just a single instance of `ChatClient` in your app.

- `Controller`s are lightweight and disposable objects that allow you to interact with objects in the chat system. See point 4 for more info.

- Model objects like `ChatUser`, `ChatChannel`, `ChatMessage`, etc. are lightweight immutable snapshots of the underlying chat objects at the given time.

3. **The most typical interaction with the `StreamChat` framework can be described as:**
    1. Create the `ChatClient` object and keep a reference to it - most likely when your app starts:
    2. Ask the `ChatClient` for a controller to the entity you're interested in:
    3. Use the controller to modify the underlying entity or get the latest model snapshot of the object and update the UI with it.

4. **Controllers can have a very short lifespan and can be used for simple mutations like:**

```swift
chatClient
  .channelController(for: <ChannelId>)
  .createNewMessage(text: "My first message")
```

5. **Controllers can be also used for continuous observations of the given object.** You can also choose the preferred way you want to be notified about the changes:

a) delegates

```swift
let channelController = chatClient.channelController(for: <ChannelId>)
channelController.delegate = self
channelController.synchronize()

func channelController(
  _ channelController: ChatChannelController,
  didUpdateChannel channel: EntityChange<ChatChannel>
) {
	self.title = channel.name
}
```

      b) `Combine` publishers

```swift
let channelController = chatClient.channelController(for: <ChannelId>)

channelController
    .channelChangePublisher
    .map { $0.item.name }
    .assign(to: &self.title)
    .store(in: &cancellables)
```

      b) Or you can use the controllers directly in `SwiftUI` as observable objects

```swift
struct ChannelView: View {
    @StateObject var channelController: ChatChannelController.ObservableObject
    var body: some View {
        Text(channelController.channel.name)
    }
}
```

6.   `**StreamChatUI` components respect the open-by-default rule**. It's possible to change and adjust almost everything regarding their appearance and functionality.

The basic customization can be done via the `UIConfig` struct:

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8c92e3e6-ee45-4005-9f7b-dff0fafd167a/Screen_Shot_2021-02-26_at_18.57.52.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8c92e3e6-ee45-4005-9f7b-dff0fafd167a/Screen_Shot_2021-02-26_at_18.57.52.png)

7.   **You can easily inject a `StreamChatUI` component subclass to the framework no matter how deep in the hierarchy the class is used** using the `UIConfig` struct:
`UIConfig.default.messageList.reactionView = MyCustomReactionViewSubclass.self`

8.   **The default layout of `StreamChatUI` components if defined using auto-layout constraints with the priority of `900`.** This makes it easy in your subclasses to modify the existing layout by adding just the minimal set of constraints with a higher priority. In case you need to change the layout completely, don't call `super.setUpLayout()` in your subclass and provide the full layout yourself.

9.   **The components of `StreamChatUI` behave almost the same behavior as native UIKit components.** They respect `tintColor` and `layoutMargins`, they react to dynamic font size changes, and they support the dark mode out of the box.

10.   **The whole SDK is fully open sourced on GitHub** and in case you need it, you can always see the what's happening inside. This makes the debugging and bug fixing much easier.