# StreamChat Controllers Overview

This page contains a list of all available controllers withing `StreamChat`, including their short description.

---

#### `CurrentChatUserController`
Used for operations related to the current user, like setting the current user, observing its changes, observing a connection status of the system, etc.

*Typical usage:* Current user profile screen, a log-in screen, connection status banned (connecting/connected), ...

&nbsp;

#### `ChatUserController`
Used for operations related to any user of a chat, like muting, getting user info, and observing its changes.

*Typical usage:* User profile screen, quick actions on a user ("Mute user"), ...

&nbsp;

#### `ChatUserListController`
Used to get a list of all users in the chat app. You can also specify `UserListQuery` to filter the users. Supports pagination.

*Typical usage:* Show list of all users in the app.

&nbsp;

#### `ChatChannelMemberController`
Used for operations related to a member of a channel, like banning, getting member info, and observing its changes.

*Typical usage:* Member profile screen, quick actions on a member ("Ban user"), ...

&nbsp;

#### `ChatChannelMemberListController`
Used to get a list of all members of a channel. You can also specify `MemberListQuery` to filter the members. Supports pagination.

*Typical usage:* Show list of all members in the channel.

&nbsp;

#### `ChatMessageController`
Used for operations related to a message, like deleting the message, adding reacting, and observing its changes.

*Typical usage:* Message detail screen, quick actions on a message ("Add Reaction"), ...

&nbsp;