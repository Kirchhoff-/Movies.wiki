### The grouping of interfaces and their implementations 
Task - [#652](https://github.com/Kirchhoff-/Movies/issues/652);

Pull request - [#662](https://github.com/Kirchhoff-/Movies/pull/662);

### Logic of working with the colors
Task - [#654](https://github.com/Kirchhoff-/Movies/issues/654);

Pull request - [#714](https://github.com/Kirchhoff-/Movies/pull/714);

The idea was to make a single source of truth for colors and limit work with other APIs as much as possible. Therefore, to work with colors we use our `Colors.kt` class. 

There are only two exceptions to this rule:
- We use colors to customize the theme in xml;
- We can use the color API in the `view` modules since we want the views to be as independent as possible from the main application.

### Creation of data classes
Task - [#681](https://github.com/Kirchhoff-/Movies/issues/681)

Pull request - [#734](https://github.com/Kirchhoff-/Movies/pull/734)