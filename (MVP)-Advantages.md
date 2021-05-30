<p align="center">
  <img src="https://github.com/devrath/devrath/blob/master/images/adventages.jpeg">
</p>

* Clear separation of responsibilities between components. This separation allows for an easier understanding and maintenance of the codebase. Modularity allows you to e.g. switch to a different implementation of view component in order to completely change the application's UI, while all other components remain intact.
* Easier testing. Since there are well-defined boundaries between components, it becomes much easier to test each component in isolation (by e.g. mocking other components).
* Different people can work on different layers without depending on each other.
* Low-cost Maintenance compared to MVC pattern, since fixing the bug and removing a component is easier.