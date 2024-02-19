# `The MVI also has layers`

## `View Layer`
* Displays the objects in the `layout/composable`.
* It observes the model state using `rxJava/Flow`

## `Model`
* The `model` is what the `view` observes. The model is observed by the view.
* Model also holds the state of the view.

## `Intent`
* The `model` receives the `intent` from the `user(view)`.
* `Intent` in MVI means -> The intent to do something, It not related to android component.
* `Ex:` User actions.
