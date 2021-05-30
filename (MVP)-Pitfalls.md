<p align="center">
  <img width="600" height="300" src="https://github.com/devrath/devrath/blob/master/images/pitfalls.png">
</p>

* Not every aspect of `MVP` is good because there are certain shortcomings or disadvantages in this type of pattern
* At any moment of time, the activity gets destroyed and the reference to the view will be there in the presenter. The presenter might send a callback to the view attached to it but the view might have already been destroyed.
  * Earlier we could call a method when onDestry of view is called in the presenter and set the view to null, But now kotlin null saftey feature prevents it.
* Presenter code reuse is not that easy, because most of the business logic exists in the presenter and the presenter code might become large, re-using the presenter in other places will have un-necessary businees logic attached to it which might not be of use in that perticular scenario. We can have many base presenters and segrigate functionalities but it will be a tedious and better architecture is availab le instead of this to handle in a better way. 
