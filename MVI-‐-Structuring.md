# `MVI compared to other architectures`
* We can choose several architectures to create a scalable application.
* Some of the architectures include MVP, MVC, MVVM that uses imperative programming. In these architectures, Developers use declarative programming.


# `The MVI also has layers`

## `View Layer`
* Displays the objects in the `layout/composable`.
* It observes the model state using `rxJava/Flow`

## `Model`
* The model represents a state, The models in the MVI should be immutable to ensure unidirectional data flow between them and other layers in the architecture
* The `model` is what the `view` observes. The model is observed by the view.
* Model also holds the state of the view.

## `Intent`
* The `model` receives the `intent` from the `user(view)`.
* `Intent` in MVI means -> The intent to do something, It is not related to Android component.
* `Ex:` User actions.
