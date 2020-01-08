
Messages have actions. They will appear if a user will long press on a message.

### Actions
- `.reactions`
- `.reply`
- `.edit`
- `.muteUser`
- `.flagMessage`
- `.flagUser`
- `.banUser`
- `.copy`
- `.delete`

### Customization

#### Properties
`ChatViewController` has `messageActions` and `defaultMessageActions` properties.

You can customize a list of message actions:
- override `defaultMessageActions` in your subclass:
```swift
override var defaultMessageActions: ChatViewController.MessageAction {
    return [.reactions, .copy]
}
```
- change `messageActions` when you initialize `ChatViewController`:
```swift
let chatViewController = ChatViewController()
chatViewController.messageActions = [.reactions, .copy]
```
or
```swift
class MyChatViewController: ChatViewController {
    required init?(coder aDecoder: NSCoder) {
        super.init(coder: aDecoder)
        messageActions = [.reactions, .copy]
    }
}
```
#### Method
You can override long-press action with this method of `ChatViewController`:
```swift
open func showActions(from cell: UITableViewCell, for message: Message, locationInView: CGPoint)
```