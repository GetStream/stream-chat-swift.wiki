Rx is a generic abstraction of computation expressed through Observable<Element> interface. 
[RxSwift](https://github.com/ReactiveX/RxSwift) is the Swift implementation of Rx.

Stream uses RxSwift to enable easy composition of asynchronous operations and event/data streams. You can check [their quick start guide](https://github.com/ReactiveX/RxSwift/blob/master/Documentation/GettingStarted.md) if you're not familiar with RxSwift.

### Debugging RxSwift

[Here's](https://github.com/ReactiveX/RxSwift/blob/master/Documentation/GettingStarted.md#debugging) the official Debugging guide.

You can just put `.debug("my debug label")` to any `Observable` to enable debug logging.