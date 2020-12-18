When writing LLC unit tests, make sure you follow this basic checklist. It should help you write the tests the way they are stable and non-flaky. Because the majority of our tests are happening asynchronously, following this checklist should help you find possible race conditions and other problems.

- [ ] Use `StressTestCase` as the test superclass whenever there's multithreading involved. It will help you identify issues during our nightly stress test runs.
- [ ] Mock classes should use `Atomic` wrapper for their properties to prevent crashes when writing and reading happen at the same time.
- [ ] Use `AssertAsync.canBeReleased` in the `tearDown()` method to verify the objects you're testing are properly released from the memory.
- [ ] The order of `AssertAsync.canBeReleased` calls matter, and it should be done in the reversed order as the dependency tree. 

  Example:
  ```swift
  // Dependency tree: `Environment` -> `Client` -> `Controller`

  AssertAsync {
    Assert.canBeReleased(&controller)
    Assert.canBeReleased(&client)
    Assert.canBeReleased(&environment)
  }
  ```

- [ ] Unless it's the point of the tests, don't use `Client` in tests in the "production" setup, with the default background workers. Most of the time you want to use `Client.mock` instead.

- [ ] Be careful when mutating `@Atomic` collections.
  ```swift
  @Atomic var pendingIds: Set<String> = []
  
  // ❌ WRONG 
  pendingIds.insert("new id")

  // ✅ CORRECT 
  pendingIds.mutate { $0.insert("new id") }
  ```

- [ ] Always insert new entities to CoreData using `NSEntityDescription.insertNewObject`, never using `EntityName(context:)`. The latter uses the `NSManagedObjectModel.entity` static method and it doesn't play well with unit tests.