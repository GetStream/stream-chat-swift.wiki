You can add an extra data to channels, messages or attachments.

1. You need to create a `Codable` type for your extra data. For example:
```swift
struct ChannelInfo: Codable {
    let info: String
}

struct Action: Codable {
    let title: String
}

struct Product: Codable {
    let id: String
}
```

2. Register once your extra data types for the decoding. For example:
```swift
ExtraData.decodableTypes = [.channel(ChannelInfo.self), 
                            .message(Action.self), 
                            .attachment(Product.self)]
```

3. Add extra data:
```swift
// Some extra data.
let channelInfo = ChannelInfo(info: "Here you can buy our products")
let messageAction = Action(title: "Buy")
let product = Product(id: "iPhoneXsMax")

// Add to a channel.
let channel = Channel(id: "apple", extraData: channelInfo)
    
// Add to an attachment.
let attachment = Attachment(type: .link,
                            title: "iPhone Xs Max",
                            url: URL(string: "https://www.apple.com/iphone/"),
                            imageURL: URL(string: "https://store.storeimages.cdn-apple.com/4982/as-images.apple.com/is/iphone-xs-max-gold-select-2018"),
                            extraData: product)

// Add to a message.
let message = Message(text: "Do you want to buy it now?", attachments: [attachment], extraData: messageAction)
```

4. Get a parsed extra data in response or from web socket events. For example:
```swift
// Create a channel.
channel.query(pagination: .limit(1))
    .subscribe(onNext: { response in 
        // The channel will have an `ExtraData` object with a data of `ChannelInfo`.
        print(response.channel.extraData?.data as? ChannelInfo)
    })
    .disposed(by: disposeBag)

// ... later when the channel will be created

// Send a new message.
channel.send(message: message)
    .subscribe(onNext: { response in 
        // The message will have an `ExtraData` object with a data of `Action`.
        print(response.message.extraData?.data as? Action)
        // The message attachment will have an `ExtraData` object with a data of `Product`.
        print(response.message.attachments.first?.extraData?.data as? Product)
    })
    .disposed(by: disposeBag)
```

### Multiple extra data types

If you need to use different types for channels, messages or attachments you need to wrap it in some container `Codable` type. For example:

```swift
enum MessageExtraData: Codable {
    case action(Action)
    case product(Product)
}

ExtraData.decodableTypes = [.message(MessageExtraData.self)]

// Create an extra data for a message:
let extraData = MessageExtraData.product(Product(id: "iPhoneXs"))

let message = Message(text: "We recommend this iPhone", extraData: extraData)

// Send a new message.
channel.send(message: message)
    .subscribe(onNext: { response in 
        if let extraData = response.message.extraData?.data as? MessageExtraData,
          case .product(let product) = extraData {
            // Show product info.
        }
    })
    .disposed(by: disposeBag)
```

Or if you need to attach several extra data objects of the same type:
```swift
ExtraData.decodableTypes = [.message(Product.self)]

let iPhoneXs = Product(id: "iPhoneXs")
let iPhoneXsMax = Product(id: "iPhoneXsMax")
let message = Message(text: "Select from this list", extraData: [iPhoneXs, iPhoneXsMax])

// Send a new message.
channel.send(message: message)
    .subscribe(onNext: { response in 
        if let products = response.message.extraData?.data as? [Product] {
            // Show products
        }
    })
    .disposed(by: disposeBag)
```