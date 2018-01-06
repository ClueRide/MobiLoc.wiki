<< Diagram of Test Environment>>

_Currently capturing notes for working with getting Jasmine tests going._

# Angular Test Bed
https://medium.com/google-developer-experts/angular-2-testing-guide-a485b6cb1ef0

# Building a Spec
* Use a TestBed for Pages, Components, and Directives.  This helps setup the dependency injection that can mimic the environment for those pieces.
* Do not use the TestBed for Services or Pipes. These are better served using Mocks and Spies.

## Instantiating the code under Test
* Define the type/class under test at the top. For an example supporting the test of the `ImageCapturePage` class:

    `let toTest: ImageCapturePage;`

* For the TestBed:
  * Under the `providers`, list out the classes injected into the class under test.

# Debugging
## Overall
* https://medium.com/@leetheguy/the-best-way-to-debug-an-ionic-app-on-a-device-79833bef5d1d
## From Browser using Chrome Developer Tools
* `ng.probe($0).componentInstance` as mentioned here: https://juristr.com/blog/2016/02/debugging-angular2-console/


