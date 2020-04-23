## Stream Dashboard Setup

You need to setup Push Notifications in Stream Dashboard. Please check [docs](https://getstream.io/chat/docs/js/#push_introduction).

**Push Notifications Template for APN**
```
{
    "aps": {
        "alert": {
            "title": "{{ sender.name }} @ {{ channel.name }}",
            "body": "{{ message.text }}"
        },
        "badge": {{ unread_count }},
        "category": "NEW_MESSAGE",
        "sound": "default"
    },
    "channel_id": "{{ channel.id }}",
    "channel_type": "{{ channel.type }}",
    "message_id": "{{ message.id }}"
}
```

## Your Project Settings

You need to enable Push Notifications capability in your project settings to make it works.

## User Notifications Permissions

To make notifications works you have to ask a user for notifications permissions.

You can handle the notification permissions yourself and you don't need to use Stream's `Notifications` singleton. We've incorporated this singleton to make notifications setup easier.

### Onboarding
Usually, apps have an onboarding to prepare users for permissions, because if he denied permissions for the first time, then another way to enable permissions will be to ask the user to change notifications permissions in Settings.

When a user is ready to setup permissions you can call:
```swift
Notifications.shared.askForPermissions()
```

### Regular Launch

On each time when your app is started and a user passed an onboarding you call this:

```swift
Notifications.shared.askForPermissionsIfNeeded()
```

> ⚠️ If a user changed notifications permissions in Settings you need to call `askForPermissionsIfNeeded()` again.

## A User Device

### Add a User Device

We need to register a user device for push notifications. Add this code to add a device to a user:

```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Client.shared.addDevice(deviceToken: deviceToken).subscribe().disposed(by: disposeBag)
}
```

### Remove a User Device

When a user logged out you need to unregister his device before that to avoid sending push notifications to his old device:

```swift
if let currentDevice = User.current?.currentDevice {
    Client.shared.removeDevice(deviceId: currentDevice.id).subscribe().disposed(by: disposeBag)
}
```

## Handle Push Notifications

Setup push notifications handler in your `AppDelegate` to navigate a user to your chat screen with a new message:

```swift
Notifications.shared.showNewMessage = { messageReference in
    // Show a ChatViewController with a given messageReference.
    print("Push notification received for ", 
        messageReference.channelType,
        messageReference.channelId,
        messageReference.messageId,)
}
```

>
> This could be useful to get a `MessageReference` from a notification in your delegate:
> `Notifications.parseMessageReference(response: notificationResponse)` ([docs](https://getstream.github.io/stream-chat-swift/core/Classes/Notifications.html#/s:14StreamChatCore13NotificationsC21parseMessageReference20notificationResponseSS9channelId_AA11ChannelTypeO0jM0SS07messageK0tSgSo014UNNotificationI0C_tFZ))

You can enable automatically clear application icon badge when your app becomes active:

```swift
Notifications.shared.clearApplicationIconBadgeNumberOnAppActive = true
```