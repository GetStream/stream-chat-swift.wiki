A list of names and terms used in the framework and documentation.

- **User:** A user entity in a chat app. It's uniquely identified by a `UserId`. Users can't be created directly from the Swift SDK. They must be created by your backend service.

- **CurrentUser:** A user entity that is currently signed-in. Users can't be created directly from the Swift SDK. Your backend service which should provide the Swift SDK with a token to authenticate the current user with.

- **Channel:** A channel contains messages, a list of people that are watching the channel, and optionally a list of members (for private channels). In other words - when you open a messaging the app, the various conversations you see there are "channels". A channel can be a private conversation between two users or a public live-stream-like channel with thousands of users watching it.

- **Member:** A member is a user that belongs to specific a channel. It contains some additional information about the channel membership. One "user" entity can be represented as multiple "member" entities in various channels.

- **Watcher:** 

- **Client:**

- **Controller:**