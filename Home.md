# Is my project eligible?

You're of course welcome to add any project to the community build and run the build yourself locally.

But should you submit a pull request to be added to the official build?

### Technical requirements

* Your project must work with Scala 2.11 and/or 2.12.
* Your project must have an sbt build. (It doesn't need to be the main build that you use yourself, but it must exist and work.)
* Your project must be an open-source project hosted in a public Git repository.
 * At the moment, everything in the community build is hosted on GitHub. We assume other hosting services would work, though.
 * If you use a different version control system such as Subversion or Mercurial, consider establishing a Git mirror.
* Your project must not be Scala.js-only; it must support Scala on the JVM. (It's fine if both are supported, but at present we are only targeting JVM Scala.)
* All of your transitive Scala dependencies must be in the community build as well.
 * Furthermore, your project must be source-compatible with the versions of those dependencies that are in the community build. (Everything in the community build is built from source, so it doesn't matter what exact version your `libraryDependencies` lists; dbuild will override it.)

some non-requirements:

* It's fine if you support multiple Scala versions via sbt's cross-building feature, or by branching. dbuild can cope either way.
* It's fine if you only want certain subprojects in your build included.
* It's fine to use any sbt plugin in your build. (We don't build these from source.)
* It's best if we can run your tests too, but if we have to disable them and canonly check to make sure your code compiles, well, it's better than nothing.

we _don't_ accept:

* sbt plugins, since sbt still uses Scala 2.10
 
### Other requirements

At present, everything in the community build is an established open-source library on which a substantial number of other projects depend.

In the future, we might broaden the scope, but for now, we cannot accept other kinds of projects.

#### Aww, really?

Sorry, yeah.

You probably have two motives:

1. To help us test new versions of Scala
2. To find out early if a change to Scala breaks your project

Re goal #1: thank you! Your interest and concern is very much appreciated.

But for both goals, you don't really need dbuild. We publish nightly builds of Scala 2.11 and 2.12, so you can just do your testing with those.

It would be marvelous, and we would be grateful, if you used your own preferred CI setup (for example, Travis-CI) to routinely build your own project against the latest nightly builds of Scala 2.11 and/or 2.12. Please let us know (for example, by opening a bug report, or by talking to us on Gitter, the mailing lists, etc) about any suspected regressions that you find.
