Rx is a generic abstraction of computation expressed through Observable<Element> interface. 
[RxSwift](https://github.com/ReactiveX/RxSwift) is the Swift implementation of Rx.

Stream uses RxSwift to enable easy composition of asynchronous operations and event/data streams. You can check [their quick start guide](https://github.com/ReactiveX/RxSwift/blob/master/Documentation/GettingStarted.md) if you're not familiar with RxSwift.

### Debugging RxSwift

[Here's](https://github.com/ReactiveX/RxSwift/blob/master/Documentation/GettingStarted.md#debugging) the official Debugging guide.

You can just put `.debug("my debug label")` to any `Observable` to enable debug logging.

**Example**

```swift
let subscription = myInterval(.milliseconds(100))
    .debug("my probe")
    .map { e in
        return "This is simply \(e)"
    }
    .subscribe(onNext: { n in
        print(n)
    })

Thread.sleepForTimeInterval(0.5)

subscription.dispose()
```

will print

```
[my probe] subscribed
Subscribed
[my probe] -> Event next(Box(0))
This is simply 0
[my probe] -> Event next(Box(1))
This is simply 1
[my probe] -> Event next(Box(2))
This is simply 2
[my probe] -> Event next(Box(3))
This is simply 3
[my probe] -> Event next(Box(4))
This is simply 4
[my probe] dispose
Disposed
```