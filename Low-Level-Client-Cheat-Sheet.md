This cheat sheet provides additional information to the official [Low Level Client documentation](https://getstream.io/chat/docs/introduction/?language=swift) on our website. You can find here more detailed information, richer code snippets, and commentary to the provided solution.

## Chat Client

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

Another approach is to create `ChatClient` instance only locally and pass it down to the view controller hierarchy. For example:

```swift
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        let config = ChatClientConfig(apiKey: APIKey("qk4nn7rpcn75"))
        let chatClient = ChatClient(config: config)
        

        return true
    }
}
```




### How Many `ChatClient` Instances Do I Need?

For the absolute majority of use cases, one instance of `Client` object is needed for an app. 

**You need multiple `Client` instances in one app when:**
- You want to simultaneously show content from multiple different chats (with different `AppId` values)
- You want to simultaneously show the same content as seen for different kinds of users. For example, the left window for an admin user, the right window for an anonymous user. In this case, it's recommended to always use `isLocalStorageEnabled = false` configuration.


## User

### Setting the current user

```swift
let currentUserId: UserId = "add the real user Id here"
let extraData = NameAndImageExtraData(name: "Luke Skywalker", imageURL: URL(string: "StarWars.com/Luke.jpeg")) 
let accessToken: Token = "user-specific token"

chatClient.currentUserController
    .setUser(userId: currentUserId, userExtraData: extraData, token: token) { error in 
       if error == nil {
           // user sucessfully set
       }
    }
```

If you want to set the current user as an **anonymous user**:
```swift
chatClient.currentUserController.setAnonymousUser()
```

If you want to set the current user as a **guest user**:
```swift
let currentUserId: UserId = "add the real user Id here"
let extraData = NameAndImageExtraData(name: "Luke Skywalker", imageURL: URL(string: "StarWars.com/Luke.jpeg")) 

// guest users don't need access tokens

chatClient.currentUserController
    .setUser(userId: currentUserId, userExtraData: extraData) { error in 
       if error == nil {
           // user sucessfully set
       }
    }
```


### Logging out

It's not possible to log out a user because the `Client` instance must always have a user assigned. 

**However, you can simulate this behavior by:**

**Destroying the current `Client` instance**

You can simply destroy all references to the `Client` instance once you don't need it. Every `Controller` holds a strong reference to the parent `Client` instance. You can use this to your advantage and have your view controllers holding a strong reference to `Client`. Once all view controllers are deallocated, so is the `Client` instance.

or **Setting the current user as anonymous**
```swift
chatClient.currentUserController.setAnonymousUser()
```


or **Disconnecting the client**

This makes the `Client` instance stop receiving any updates from the server. You can later reconnect without having to set the current user again.
```swift
chatClient.connectionController.disconnect()

// when you want to reconnect

chatClient.connectionController.connect { error in 
    if error == nil {
       // connection successfull
    }
}
```


```swift
let currentUserId: UserId = "add the real user Id here"
let extraData = NameAndImageExtraData(name: "Luke Skywalker", imageURL: URL(string: "StarWars.com/Luke.jpeg")) 
let accessToken: Token = "user-specific token"

chatClient.setUser(
    userId: currentUserId, 
    userExtraData: extraData, 
    token: token
) { error in 
    if error == nil {
        // user sucessfully set
    }
}
```


### Channel List

### Channel

### Messages


### Working with Custom Extra Data