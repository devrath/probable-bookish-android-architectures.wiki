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
  <img src="https://github.com/devrath/probable-bookish-android-architectures/blob/main/assets/mvvm_repository_pattern.png">
</p>


### `MVVM + Repository Pattern` block diagram
<p align="center">
  <img src="https://github.com/devrath/probable-bookish-android-architectures/blob/main/assets/mvp_architecture_repository_pattern.png">
</p>


### Using the android architecture component in MVVM
* Why not - of course, yes.
* Instead of the `contract` that exists between `view` and `presenter`, We can use a `LiveData` 