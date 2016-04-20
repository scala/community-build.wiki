## What is this? Why?

see the [README](https://github.com/scala/community-builds/blob/2.11.x/README.md)

## Who maintains this?

Primarily the Scala team at Lightbend, with help from the dbuild maintainers and others at Lightbend and EPFL. We welcome community participation as well.

See the repo [commit log](https://github.com/scala/community-builds/commits/2.11.x) to see who specifically has been most active recently.

## Where does this run?

The community build is typically run as part of Scala's
CI infrastructure, as documented in the
[scala-jenkins-infra README](https://github.com/scala/scala-jenkins-infra/blob/master/README.md).

Build results are viewable on [scala-ci.typesafe.com](https://scala-ci.typesafe.com).
(For example, see the [2.11.x results](https://scala-ci.typesafe.com/job/scala-2.11.x-integrate-community-build/).)

Sometimes we manually trigger a run in order to test a pull request in the scala/scala repo. Note that in the Jenkins parameters, you can specify e.g. `scala/scala.git#pull/4837/head` as the commit to be tested.

See also the "Local runs" section of [[Maintenance]]

## What variations of the build exist?

There are currently three:

| Scala version | JDK version | branch name   | Jenkins job |
|---------------|-------------|---------------|-------------|
| 2.11.x        | 6           | `2.11.x`      | [link](https://scala-ci.typesafe.com/job/scala-2.11.x-integrate-community-build/) |
| 2.11.x        | 8           | `2.11.x-jdk8` | [link](https://scala-ci.typesafe.com/job/scala-2.11.x-jdk8-integrate-community-build/) |
| 2.12.x        | 8           | `2.12.x`      | [link](https://scala-ci.typesafe.com/job/scala-2.12.x-integrate-community-build/) |

Further details on the three builds is [here](https://github.com/scala/community-builds/wiki/Maintenance#the-three-builds).

## Is my project eligible?

see [[Eligibility]]

## Is Scala.js supported?

Sorry, not yet. We do build Scala.js itself and run its tests, but we cannot (yet?) build Scala.js-based projects.

Of course, many projects support both JVM Scala and Scala.js. That's not a problem for the community build; we just disable the Scala.js portion.

## How do I add my project?

On the appropriate branch or branches (2.11.x, 2.12.x, etc), edit `common.conf` and submit a PR with the change. (The PR doesn't necessarily need to be fully baked; it can be a starting point for conversation.)

The [dbuild documentation](http://typesafehub.github.com/dbuild) might help.
Especially the "Building a single target project" [part](http://typesafehub.github.io/dbuild/0.9.1/dbuild.html#building-a-single-target-project).

see also [[Maintenance]] for a great deal of relevant practical advice

## How do I help maintain the community build?

see [[Maintenance]]

## Where I can talk to someone about this?

Good starting places for new folks to ask general questions about this include:

  * https://gitter.im/scala/contributors
  * https://groups.google.com/forum/#!forum/scala-internals

Detailed technical discussion can happen on https://gitter.im/scala/community-builds.

And of course, we can also talk on issues and pull requests in this repo.