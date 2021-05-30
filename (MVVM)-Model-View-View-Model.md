## Improvement from MVC, MVP to a better Architecture
* To overcome the drawbacks of MVC, MVP architecture modifications were done to segregate it to a better representation of architecture called Model-View-ViewModel.
* It is one of the very popular ways of structuring the android code.
* MVVM helps you to separate your code into many layers that let you have your own responsibilities.
* Code becomes more `readable`, `testable`, `maintainable`.
* The codebase stands the test of time.

| **`Contents`** |
| ---- |
| [MVVM block diagram](https://github.com/devrath/probable-bookish-android-architectures/wiki/(MVVM)-Model-View-View-Model#mvvm-block-diagram) |
| [MVVM + Repository Pattern block diagram](https://github.com/devrath/probable-bookish-android-architectures/wiki/(MVVM)-Model-View-View-Model#mvvm--repository-pattern-block-diagram) |
| [Using the android architecture component in MVVM](https://github.com/devrath/probable-bookish-android-architectures/wiki/(MVVM)-Model-View-View-Model#using-the-android-architecture-component-in-mvvm) |


***


### `MVVM` block diagram
<p align="center">
  <img src="https://github.com/devrath/probable-bookish-android-architectures/blob/main/assets/mvp_architecture_simple.png">
</p>

* Different people use different variations of the `MVP pattern`.
* Common and the most popular type of `MVP pattern` is by using a contract between the `view` and the `presenter`
* The `contract` is an `interface` between the `view` and the `presenter` 
* The `view` calls a method to initiate an action in the `presenter`, the action can be to fetch the data from the `model`.
* Finally once the `data` is retrieved from the `model` the `presenter` notifies the `view` via the `callback from the contract`.

### `MVVM + Repository Pattern` block diagram
<p align="center">
  <img src="https://github.com/devrath/probable-bookish-android-architectures/blob/main/assets/mvp_architecture_repository_pattern.png">
</p>

* A `repository` is used to manage the data from `API` and `loacal database`.
* We condider **`Model`** **=** **`Repository`** **+** **`API`** **+** **`Local Database`**

### Using the android architecture component in MVVM
* Why not - of course, yes.
* Instead of the `contract` that exists between `view` and `presenter`, We can use a `LiveData` 