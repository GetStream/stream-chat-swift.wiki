This cheat sheet provides additional information to the official [Low Level Client documentation](https://getstream.io/chat/docs/introduction/?language=swift) on our website. You can find here more detailed information, richer code snippets, and commentary to the provided solution.

## Chat Client

### -> Creating a New Instance of Chat Client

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
    ) -> Bool {
        let config = ChatClientConfig(apiKey: APIKey("qk4nn7rpcn75"))
        let chatClient = ChatClient(config: config)
        
        let rootViewController = YourMainViewController(chatClient: chatClient)
        
        // your code to make rootViewController visible

        return true
    }
}
```




### -> How Many `ChatClient` Instances Do I Need?

For the absolute majority of use cases, one instance of `Client` object is needed for an app. 

**You need multiple `Client` instances in one app when:**
- You want to simultaneously show content from multiple different chats (with different `AppId` values)
- You want to simultaneously show the same content as seen for different kinds of users. For example, the left window for an admin user, the right window for an anonymous user. In this case, it's recommended to always use `isLocalStorageEnabled = false` configuration.


## User

### -> Setting the current user

```swift
let currentUserId: UserId = "add the real user Id here"
let extraData = NameAndImageExtraData(name: "Luke Skywalker", imageURL: URL(string: "StarWars.com/Luke.jpeg")) 
let accessToken: Token = "user-specific token"

chatClient.currentUserController()
    .setUser(userId: currentUserId, userExtraData: extraData, token: token) { error in 
       if error == nil {
           // user sucessfully set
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
           // user sucessfully set
       }
    }
```


### -> Logging out

It's not possible to log out a user because the `Client` instance must always have a user assigned. 

**However, you can simulate this behavior by:**

- **Destroying the current `Client` instance**

You can simply destroy all references to the `Client` instance once you don't need it. Every `Controller` holds a strong reference to the parent `Client` instance. You can use this to your advantage and have your view controllers holding a strong reference to `Client` via the controllers they own. Once all view controllers are deallocated, so are the controller and finally the `Client` instance.

- or **Setting the current user as anonymous**
```swift
chatClient.currentUserController().setAnonymousUser()
```


- or **Disconnecting the client**

This makes the `Client` instance stop receiving any updates from the server. You can later reconnect without having to set the current user again.
```swift
chatClient.connectionController().disconnect()

// when you want to reconnect

chatClient.connectionController().connect { error in 
    if error == nil {
       // connection successfull
    }
}
```

## Channel List

### -> Getting the Channels with the Current User as Member

- **Using delegates**

```swift
class ChannelsViewController: UIViewController {

   let channelListController = chatClient.channelListControler(filter: .in("members", [chatClient.currentUserId]))

   override func viewDidLoad() {
       super.viewDidLoad()
       channelListController.delegate = self

       // update your UI with the cached channels first, for example by calling reloadData() on UITableView
       let locallyAvailableChannels = channelListController.channels

       // call `synchronize()` to get update the cached data. the updates will be delivers using delegate methods
       channelListController.synchronize()
   }
}

extension ChannelsViewController: ChannelListControllerDelegate { 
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

- **Using Combine**
```swift
class ChannelsViewController: UIViewController {

   let channelListController = chatClient.channelListControler(filter: .in("members", [chatClient.currentUserId]))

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
   }
}
```

- **Using SwiftUI**
```swift

// View definition
struct ChannelListView: View {
    // TODO: It's safer to use `@StateObject` here because `@ObservedObject` can sometimes release the
    // reference and this will crash.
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
            // call `synchronize()` to get update the cached data
            channelList.synchronize() 
        }
    }
}

// Usage
let channelListController = chatClient.channelListControler(filter: .in("members", [chatClient.currentUserId]))
let view = ChannelListView(channelListController: channelListController)

```


## Channel

### -> Getting Messages in the Channel

- **Using delegates**

```swift
class ChannelsViewController: UIViewController {

   let channelListController = chatClient.channelListControler(filter: .in("members", [chatClient.currentUserId]))

   override func viewDidLoad() {
       super.viewDidLoad()
       channelListController.delegate = self

       // update your UI with the cached channels first, for example by calling reloadData() on UITableView
       let locallyAvailableChannels = channelListController.channels
   }
}

extension ChannelsViewController: ChannelListControllerDelegate { 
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
} lj  
```

- **Using Combine**
```swift
class ChannelsViewController: UIViewController {

   let channelListController = chatClient.channelListControler(filter: .in("members", [chatClient.currentUserId]))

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
   }
}
```

- **Using SwiftUI**
```swift

// View definition
struct ChannelListView: View {
    // TODO: It's safer to use `@StateObject` here because `@ObservedObject` can sometimes release the
    // reference and this will crash.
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
            // call `synchronize()` to start updating the cached data
            channelList.synchronize() 
        }
    }
}

// Usage
let channelListController = chatClient.channelListControler(filter: .in("members", [chatClient.currentUserId]))
let view = ChannelListView(channelListController: channelListController)

```




### -> Creating a new Channel

### -> Creating a new 1-1 Channel


## Messages

### Working with Custom Extra Data

## Under the Hood

This section contains additional information about the SDK which might help you use it in the best possible way. However, for the majority of use cases, you don't need to know such details to successfully use it in your project.

### Ownership Model

