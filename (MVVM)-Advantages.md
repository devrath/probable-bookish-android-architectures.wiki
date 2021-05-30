## (MVVM) Advantages
* Since we are using `LiveData` to communicate between `view` and the `view-model`
  * Ensures your UI matches your data state
  * No memory leaks
  * No crashes due to stopped activities
  * No more manual lifecycle handling
  * Always up to date data
  * Proper configuration changes
  * Sharing resources
* Most important advantage of using `view-model` being it can handle configuration changes, meaning even when `activity/fragment` is destroyed and recreated the `view-model` is not destroyed immediately meaning it can retain the date whose references are kept in the `view-model`.
* If we use `AndroidViewModel` instead of `ViewModel` we can have access to the `android context` which can be handy sometimes but ideally we should not have `android context` in `view model`, It should be available only in the `view`. We can achieve this using `DI-dependency injection` for context dependents `artifacts` in `view-model` and `repository` etc.