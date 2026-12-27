# [Testing Moving Targets](https://japgolly.github.io/blog/posts/2026/testing-moving-targets/)

## Ideal Solution
* Answers to the following questions when a test failure occurs
  * Was there more than one test failure?
  * Where in the test did the failure occur
  * What was the state of the system leading up to the failure?
* Author wants to be able to encode invariants
  * Specify things like "the count of users in the user panel list should always match the number of users displayed in the summary"
  * These would need to be checked at every step of the test
  * Solution would also be able to keep track of its internal state so that this would allow writing invariants like "displayed user count always matches number of users in internal state"
    * And then internal state is updated on certain test actions, avoiding manually testing certain conditions everywhere

## API
* Author believes that the main differentiator in the ideal solution vs. other solutions is observation
* These observations might need to be async and synchronous
* These observations may fail
* These observations may require a driver for the external system, like a database connection
* These observations don't have to observe the entire system - just the system values that your test suite cares about

```
class Obs(db: SqlConnection) {

  val userCount: Int =
    db.execute("select count(1) from users")

  val tags: Set[String] =
    db.executeList("select name from tags").toSet

  val tagCount: Int =
    tags.size
}
```

## Actions
* Actions have a name and a function that acts
* Has access to the most recent external dependencies, observation, and internal state
* Supports pre/post-conditions
* Horizontally composable so they are sequenced together to run in a certain order
* Vertically composable so they can be nested
* Conditional, if skipping XYZ action (like a login action) in certain cases (like if a user is already logged in)

### DSL
* `>>` for sequencing (i.e. order)
* `.group` to group multiple actions into a single one

```
val clickLoginButton =
  dsl.action("Click Login")(_.obs.loginButton.click) // simple name, simple action
    .updateState(_.login)                            // update state on success
    .unless(_.state.isLoggedIn)                      // conditionality

val login = (enterUsername >> enterPassword >> clickLoginButton).group("Login")
```

## Assertions
* "point" assertions that execute at a single point in time
* "around" assertions: gather data before an action and assert some state after an action
  * "assert that the user count increased by 1"
* Author uses the term "focus" as the entity that an assertion occurs on (`balance.assert.equal(0)`)

## Composition & invariants
* Author introduces two more symbolic operators: `&` for composing assertions together and `+>` for composing actions and assertions
  * `balance.assert(0) +> deposit(100) +> balance.assert(100) >> withdraw(10) +> balance.assert(90)` composes "pre conditions" and "post conditions" with an action
* Invariants are assertions but are stored separately on the `TestPlan` object itself
  * Conceptually, a `TestPlan` is made up of `Actions` and invariant `Assertions`

## Retries
* Must have a user-specifiable retry policy
* Retry should be contextual so that if the action succeeds but the post-conditions fail then only the observations and post-conditions should be retried
