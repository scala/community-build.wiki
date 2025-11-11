# Is my project eligible?

You're of course welcome to add any project to the community build and try it in the build yourself locally.

But should you submit a pull request to be added to the official build?

### Technical requirements

* Your project must target Scala 2.13. (It may also target other Scala versions.)
    * We are no longer accepting new projects for the 2.12 build.
* Your project must have an sbt 1 build.
    * It is unclear if we will ever support sbt 2.
    * If you use a different build tool such as Mill, it's still possible to include your project if you can _also_ provide an sbt 1 build for the community build's use, perhaps on a branch or in a fork.
        * Often a quite short `build.sbt` is sufficient.
        * For example, for many projects in the com-lihaoyi ecosystem we maintain minimal sbt 1 builds in our forks under the `scalacommunitybuild` organization on GitHub.
        * A common sticking point is source generation. One way to work around it is by committing the generated sources to version control in the branch or fork. That's what we do for several com-lihaoyi projects.
* Your project must be an open-source project hosted in a public Git repository.
    * At the moment, everything in the community build is hosted on GitHub. We assume other hosting services would work, though.
    * If you use a different version control system such as Subversion or Mercurial, consider establishing a Git mirror.
* Your project must target JVM Scala. (It's fine if other back ends such as Scala.js and Scala Native are supported, but we will disable those portions of your build.)
* Your project must have a stable development branch or tag we can reference.
    * If you have a branch where you never, ever commit changes that break CI, great, we'll track that. Else, we'll just point to a particular tag or SHA. (Which can then be updated from time to time.)
* Your tests should not be prone to spurious failures.
    * Note that it's really best if we can run your tests. But if we have to disable them and can only check to make sure your code compiles, well, it's better than nothing.
* Your build must not be fazed by Scala version numbers such as `2.12.1-bin-933bab2` or `2.12.1-bin-933bab2-SNAPSHOT`.
    * Instead of taking apart `scalaVersion.value` yourself, we suggest using sbt's `CrossVersion.partialVersion`.

some non-requirements:

* It's fine if you support multiple Scala versions via sbt's cross-building feature, or by branching. dbuild can cope either way.
* It's fine to only have certain subprojects in your build included.
    * Sometimes it's easiest, and still worthwhile, to get one core subproject, or a handful of them, in.

### Other requirements

Our top interest is in established open-source libraries on which a substantial number of other projects (open or closed source) depend, directly or transitively.

We also want a diverse collection of projects, to exercise Scala features and coding styles that might otherwise be under-exercised in the build. Projects that have a history of catching Scala regressions are especially good to get in.

The community build's main purpose is regression testing the Scala compiler, as a supplement to the main regression test suite that is maintained in the scala/scala repo. Inclusion remains subject to Lightbend's sole discretion. We occasionally remove projects to maintain a good cost/benefit ratio of maintaining the build from an engineering perspective, as well as the operational cost.

If you're wondering if something in particular would fit, it doesn't hurt to ask; just open a discussion or pull request on GitHub.

#### You don't want my project? Really?

You probably have two motives:

1. To help us test new versions of Scala
2. To find out early if a change to Scala breaks your project

Re goal #1: thank you! Your interest and concern is very much appreciated.

But for both goals, you don't really need dbuild. We [publish nightly builds](https://stackoverflow.com/q/40622878/86485) Scala 2.12 and 2.13, so you can just do your testing with those.

It would be marvelous, and we would be grateful, if you used your own preferred CI setup (for example, GitHub Actions) to routinely build your own project against the latest nightly builds. See https://github.com/scala/scala-dev/issues/648 for advice on this. Please let us know (for example, by opening a bug report, or by talking to us on Discourse, Discord, etc) about any suspected regressions that you find.

## What about Scala 3?

If you really want to help Scala by helping QA new Scala versions, Scala 3 is now the area of greatest need, not Scala 2.

Perhaps your project could be added to the [Scala 3 Open Community Build](https://github.com/VirtusLab/community-build3).

Please also consider adding [Scala 3 nightlies](https://docs.scala-lang.org/overviews/core/nightlies.html) to your own cross-build in your own CI.
