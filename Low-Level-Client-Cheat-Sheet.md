
This cheat sheet provides additional information to the official [Low Level Client documentation](https://getstream.io/chat/docs/introduction/?language=swift) on our website. You can find here more detailed information, richer code snippets, and commentary to the provided solutions.

#### Summary 

  - [Chat Client](#section-id-3)
    - [Creating a New Instance of Chat Client](#section-id-5)
    - [How Many ChatClient Instances Do I Need?](#section-id-46)
  - [User](#section-id-55)
    - [Setting the current user](#section-id-57)
    - [Logging out](#section-id-96)
  - [Channel List](#section-id-127)
    - [Getting the Channels with the Current User as Member](#section-id-129)
  - [Channel](#section-id-232)
    - [Getting Messages in the Channel](#section-id-234)
    - [Creating a new Channel](#section-id-337)
    - [Creating a new 1-1 Channel](#section-id-371)
  - [Messages](#section-id-402)
    - [Sending a Message](#section-id-404)
    - [Deleting a Message](#section-id-443)
    - [Editing a Message](#section-id-484)
  - [Working with Custom Extra Data](#section-id-522)
  - [Under the Hood](#section-id-524)
  
---

Didn't find what you were looking for? Open an [issue in our repo](https://github.com/GetStream/stream-chat-swift/issues) and suggest a new topic!

---

<div id='section-id-3'/>

## Chat Client

<div id='section-id-5'/>

### Creating a New Instance of Chat Client

There are several basic approaches to creating a `ChatClient` instance.

**In the most simple setup, you can create a singleton instance** of `ChatClient` and access it from everywhere:

```swift
extension ChatClient {
    /// The singleton instance of `ChatClient`
    static let shared: ChatClient = {
        let config = ChatClientConfig(apiKey: APIKey("qk4nn7rpcn75"))
        return ChatClient(config: config)
    }()
}
```

Another approach is to **create `ChatClient` instance only locally and pass it down to the view controller hierarchy**. 

For example:

```swift
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) Bool {
        let config = ChatClientConfig(apiKey: APIKey("qk4nn7rpcn75"))
        let chatClient = ChatClient(config: config)
        
        let rootViewController = YourMainViewController(chatClient: chatClient)
        
        // your code to make rootViewController visible

        return true
    }
}
```




<div id='section-id-46'/>

### How Many `ChatClient` Instances Do I Need?

For the absolute majority of use cases, one instance of `Client` object is needed for an app. 

**You need multiple `Client` instances in one app when:**
- You want to simultaneously show content from multiple different chats (with different `AppId` values)
- You want to simultaneously show the same content as seen for different kinds of users. For example, the left window for an admin user, the right window for an anonymous user. In this case, it's recommended to always use `isLocalStorageEnabled = false` configuration.


<div id='section-id-55'/>

## User

<div id='section-id-57'/>

### Setting the current user

```swift
let currentUserId: UserId = "add the real user Id here"
let extraData = NameAndImageExtraData(name: "Luke Skywalker", imageURL: URL(string: "StarWars.com/Luke.jpeg")) 
let accessToken: Token = "user-specific token"

chatClient.currentUserController()
    .setUser(userId: currentUserId, userExtraData: extraData, token: token) { error in 
       if error == nil {
           // user successfully set
       }
    }
```


If you want to set the current user as an **anonymous user**:

```swift
chatClient.currentUserController().setAnonymousUser()
```


If you want to set the current user as a **guest user**:
```swift
let currentUserId: UserId = "add the real user Id here"
let extraData = NameAndImageExtraData(name: "Luke Skywalker", imageURL: URL(string: "StarWars.com/Luke.jpeg")) 

// a guest user doesn't need an access token

chatClient.currentUserController()
    .setUser(userId: currentUserId, userExtraData: extraData) { error in 
       if error == nil {
           // user successfully set
       }
    }
```


<div id='section-id-96'/>

### Logging out

It's not possible to log out a user because the `Client` instance must always have a user assigned. 

**However, you can simulate this behavior by:**

- **Destroying the current `Client` instance**

You can simply destroy all references to the `Client` instance once you don't need it. Every `Controller` holds a strong reference to the parent `Client` instance. You can use this to your advantage and have your view controllers holding a strong reference to `Client` via the controllers they own. Once all view controllers are deallocated, so are the controllers and finally the `Client` instance.

- or **Setting the current user as anonymous**
```swift
chatClient.currentUserController().setAnonymousUser()
```


- or **Disconnecting the client**

This makes the `Client` instance stop receiving any updates from the server. You can later reconnect without having to set the current user again.
```swift
chatClient.currentUserController().disconnect()

// when you want to reconnect

chatClient.currentUserController().connect { error in 
    if error == nil {
       // connection successful
    }
}
```

<div id='section-id-127'/>

## Channel List

<div id='section-id-129'/>

### Getting the Channels with the Current User as Member

- **Using UIKit and Delegates**

```swift
class ChannelListViewController: UIViewController {

    let channelListController = chatClient.channelListController(
       query: ChannelListQuery(filter: .in("members", [chatClient.currentUserId]))
    )

    override func viewDidLoad() {
       super.viewDidLoad()
       channelListController.delegate = self

       // update your UI with the cached channels first, for example by calling reloadData() on UITableView
       let locallyAvailableChannels = channelListController.channels

       // call `synchronize()` to update the locally cached data. the updates will be delivered using delegate methods
       channelListController.synchronize()
    }
}

extension ChannelListViewController: ChannelListControllerDelegate { 
    func controller(_ controller: ChannelListController, didChangeChannels changes: [ListChange<Channel>]) {
        // The list of channels has changed. You can for example animate the changes:

        tableView.beginUpdates()        
        for change in changes {
            switch change {
            case let .insert(_, index: index):
                tableView.insertRows(at: [index], with: .automatic)
            // etc ...
            }
        }        
        tableView.endUpdates()
    }
}
```

- **Using UIKit and Combine**

```swift
class ChannelsViewController: UIViewController {

    let channelListController = chatClient.channelListController(
       query: ChannelListQuery(filter: .in("members", [chatClient.currentUserId]))
    )

    private var cancellables: Set<AnyCancellable> = []

    override func viewDidLoad() {
       super.viewDidLoad()

       // update your UI with the cached channels first, for example by calling reloadData() on UITableView
       let locallyAvailableChannels = channelListController.channels

       // Observe changes to the list from the publishers
        channelListController
             .channelsChangesPublisher
             .receive(on: RunLoop.main)
             .sink { [weak self] changes in
                // animate the changes to the channel list
             }
             .store(in: &cancellables)

       // call `synchronize()` to update the locally cached data. the updates will be delivered using channelsChangesPublisher
       channelListController.synchronize()
    }
}
```

- **Using SwiftUI**

```swift

// View definition

struct ChannelListView: View {
    @ObservedObject var channelList: ChannelListController.ObservableObject

    init(channelListController: ChannelListController) {
        self.channelList = channelListController.observableObject
    }

    var body: some View {
        VStack {
            List(channelList.channels, id: \.self) { channel in
                Text(channel.extraData.name ?? "missing channel name")
            }
        }
        .navigationBarTitle("Channels")
        .onAppear { 
            // call `synchronize()` to update the locally cached data.
            channelList.synchronize() 
        }
    }
}

// Usage

let channelListController = chatClient.channelListController(
    query: ChannelListQuery(filter: .in("members", [chatClient.currentUserId]))
)

let view = ChannelListView(channelListController: channelListController)
```


<div id='section-id-232'/>

## Channel

<div id='section-id-234'/>

### Getting Messages in the Channel

- **Using UIKit and Delegates**

```swift
class ChannelViewController: UIViewController {

   let channelController = chatClient.channelController(cid: <id of the channel>)

   override func viewDidLoad() {
       super.viewDidLoad()
       channelController.delegate = self

       // update your UI with the cached messages first, for example by calling reloadData() on UITableView
       let locallyAvailableMessages = channelController.messages

       // call `synchronize()` to update the locally cached data. the updates will be delivered using delegate methods
       channelController.synchronize()
   }
}

extension ChannelViewController: ChannelControllerDelegate { 
    func channelController(_ channelController: ChannelController, didUpdateMessages changes: [ListChange<Message>]) {
        // For example, you can animate the changes in UITableView
        tableView.beginUpdates()
        
        for change in changes {
            switch change {
            case let .insert(_, index: index):
                tableView.insertRows(at: [index], with: .automatic)
            case let .move(_, fromIndex: fromIndex, toIndex: toIndex):
                tableView.moveRow(at: fromIndex, to: toIndex)
            case let .update(_, index: index):
                tableView.reloadRows(at: [index], with: .automatic)
            case let .remove(_, index: index):
                tableView.deleteRows(at: [index], with: .automatic)
            }
        }
        
        tableView.endUpdates()
    }
}
```

- **Using UIKit and Combine**

```swift
class ChannelViewController: UIViewController {

   let channelController = chatClient.channelController(cid: <id of the channel>)

   private var cancellables: Set<AnyCancellable> = []

   override func viewDidLoad() {
       super.viewDidLoad()

       // update your UI with the cached messages first, for example by calling reloadData() on UITableView
       let locallyAvailableMessages = channelController.messages

       // Observe changes to the list of messages
        channelListController
             .messagesChangesPublisher
             .receive(on: RunLoop.main)
             .sink { [weak self] changes in
                // animate the changes to the message list
             }
             .store(in: &cancellables)
   }
}
```

- **Using SwiftUI**

```swift

// View definition
struct ChannelView: View {
    @ObservedObject var channelController: ChannelController.ObservableObject

    init(channelController: ChannelController) {
        self.channelController = channelController.observableObject
    }

    var body: some View {
        VStack {
            List(channelController.messages, id: \.self) { message in
                Text(message.text)
            }
        }
        .navigationBarTitle(channelController.channel.name ?? "Messages")
        .onAppear { 
            // call `synchronize()` to start updating the cached data
            channelController.synchronize() 
        }
    }
}

// Usage
let channelController = chatClient.channelController(cid: <channel id>)
let view = ChannelView(channelController: channelController)

```

<div id='section-id-337'/>

### Creating a new Channel

You can create a new channel by creating a `ChannelController` for it and calling `synchronize { error in ... }`. Once the completion block of `synchronize` is called, and the provided `error` is `nil`, the channel has been successfully created.

```swift
// A unique identifier of a channel
let id = UUID().uuidString

// A `ChannelId` for the new channel. `ChannelId` is a combination of channel's type and a unique identifier of the channel.
let cid = ChannelId(type: .messaging, id: id)

let controller = chatClient.channelController(
    createChannelWithId: cid, // Assign `cid` for the new channel
    members: [chatClient.currentUserId], // Add users to the new channel
    extraData: .init(name: "My new channel", imageURL: nil) // Set the name for the channel
)

// At this point, the channel is not created yet, but you can use the `controller` already. 
//
// This is handy for optimistic UI updates. You can already show the chat UI to the user while
// the channel is being created. The message sending UI should be disabled until `controller`'s state 
// changes to `remoteDataFetched`.
let someViewController = SomeViewController(channelController: controller)

// ... your code to present the view controller

// The channel is created when `synchronize { }` is called:
controller.synchronize { error in
    if error == nil {
        // The channel was successfully created
    }
} 
```

<div id='section-id-371'/>

### Creating a new 1-1 Channel

Direct messaging channels derived their `ChannelId` automatically from their members. You can create a new 1-1 channel by creating a `ChannelController` for it and calling `synchronize { error in ... }`. Once the completion block of `synchronize` is called, and the provided `error` is `nil`, the channel has been successfully created.

```swift

let newChannelMemberIds: Set<UserId> = [chatClient.currentUserId, someOtherUserId]

let controller = chatClient.channelController(createDirectMessageChannelWith: newChannelMemberIds)

// At this point, the channel is not created yet, but you can use the `controller` already. 
//
// This is handy for optimistic UI updates. You can already show the chat UI to the user while
// the channel is being created. The message sending UI should be disabled until `controller`'s state 
// changes to `remoteDataFetched`. 
// 
// If there are some existing messages between the current user and `someOtherUser`, they will
// be loaded automatically by `controller`.
let someViewController = SomeViewController(channelController: controller)

// ... your code to present the view controller

// The channel is created when `synchronize { }` is called:
controller.synchronize { error in
    if error == nil {
        // The channel was successfully created
    }
} 
```


<div id='section-id-402'/>

## Messages

<div id='section-id-404'/>

### Sending a Message

Sending a new message to a channel has several phases.

**`Message.localState` phases when sending a message:**

```
                                    ┌──▶  `nil` if success 
  `pendingSend` ──────▶ `sending` ──┤                      
                                    └─▶   `sendingFailed`                                                         
```

This makes it possible to update your UI with the new message immediately without blocking the UI.

```swift
class MyChannelViewController: UIViewController {
    let controller = ChannelController(cid: <id of the channel>)

    func sendMessage(text: String) {
        // This method creates a new message locally, initially with `localState == .pendingSend`
        controller.createNewMessage(text: text)
    }

    // Example handling for Message local state:
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) UITableViewCell { 
        ...
        let message = controller.messages[indexPath.row]
        if message.localState == .pendingSend {
            // show message as pending send

        } else if message.localState == .sendingFailed {
            // show retry button for the message
        }
        ...
    }
}
```


<div id='section-id-443'/>

### Deleting a Message

Deleting a message is performed using a `MessageController` created for the given message.

**`Message.localState` phases when deleting a message:**
```
                ┌──▶  `nil` if success 
   `deleting` ──┤                      
                └─▶  `deletingFailed`                                
```

```swift
class MyChannelViewController: UIViewController {
    let controller = ChannelController(cid: <id of the channel>)

    func deleteMessage(message: Message) {
        // Create a `MessageController` for the message you want to delete
        let messageController = controller.client.messageController(
            cid: channelController.channelQuery.cid,
            messageId: message.id
        )

        // Delete the message
        messageController.deleteMessage()
    }

    // Example handling for Message local state:
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) UITableViewCell { 
        ...
        let message = controller.messages[indexPath.row]
        if message.localState == .deleting {
            // show message as being deleted

        } else if message.localState == .deletingFailed {
            // show retry button for deleting the message
        }
        ...
    }
}
```

<div id='section-id-484'/>

### Editing a Message

Editing a message has several phases.

**`MessageModel.localState` phases when editing a message:**

```
                                    ┌──▶  `nil` if success 
  `pendingSync` ──────▶ `syncing` ──┤                      
                                    └─▶   `syncingFailed`                                                         
```

This makes it possible to update your UI with the updated message immediately without blocking the UI.

```swift
class MyChannelViewController: UIViewController {
    let controller = ChannelController(cid: <id of the channel>)

    func sendMessage(text: String) {
        // This method creates a new message locally with the `localState == .pendingSend`
        controller.createNewMessage(text: text)
    }

    // Example handling for Message local state:
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) UITableViewCell { 
        ...
        let message = controller.messages[indexPath.row]
        if message.localState == .pendingSync {
            // show message as not being synced with the servers

        } else if message.localState == .syncingFailed {
            // show retry button
        }
        ...
    }
}
```

<div id='section-id-522'/>

## Working with Custom Extra Data

WIP

<div id='section-id-524'/>

## Under the Hood

This section contains additional information about the SDK which might help you use it in the best possible way. However, for the majority of use cases, you don't need to know such details to successfully use it in your project.

WIP