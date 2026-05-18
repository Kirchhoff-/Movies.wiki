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

### Keep `UIEntertainmentPerson` and `UIPersonCredit` as separate models
At first glance, `UIEntertainmentPerson` and `UIPersonCredit` appear structurally similar, which raised the question of whether they should be merged into a single abstraction.

The goal was to reduce duplication and simplify the model layer.

The decision was made to keep these models separate.

Positive:
- clearer separation of concerns;
- stronger module boundaries;
- simpler shared abstractions;
- easier future evolution of feature-specific models.

Negative:
- some structural duplication between models remains.

Task - [Difference between `UIEntertainmentPerson` and `UIPersonCredit`](https://github.com/Kirchhoff-/Movies/issues/668)