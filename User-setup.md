## Basic setup

```swift
let user = User(id: "john-doe", name: "John Doe")
Client.shared.set(user: user, token: "<#User_Token#>")
```

## Token Provider

```swift
let user = User(id: "john-doe", name: "John Doe")
Client.shared.set(user: user) { tokenProvider in 
    // Get a token for the user from your backend.
    tokenProvider(token)
}
```
