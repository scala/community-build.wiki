## What is this? Why?

see the [README](https://github.com/scala/community-builds/blob/2.11.x/README.md)

## Who maintains this?

Primarily the Scala team at Typesafe, with help from the dbuild maintainers and others at Typesafe and EPFL. We welcome community participation as well.

See the repo [commit log](https://github.com/scala/community-builds/commits/2.11.x) to see who specifically has been most active recently.

## Where does this run?

The community build is typically run as part of Scala's
CI infrastructure, as documented in the
[scala-jenkins-infra README](https://github.com/scala/scala-jenkins-infra/blob/master/README.md).

Build results are viewable on [scala-ci.typesafe.com](https://scala-ci.typesafe.com).
(For example, see the [2.11.x results](https://scala-ci.typesafe.com/job/scala-2.11.x-integrate-community-build/).)

See also the "Local runs" section of [[Maintenance]]

## Is my project eligible?

see [[Eligibility]]

## How do I add my project?

On the appropriate branch or branches (2.11.x, 2.12.x, etc), edit `common.conf`.

The [dbuild documentation](http://typesafehub.github.com/dbuild) might help.
Especially the "Building a single target project" [part](http://typesafehub.github.io/dbuild/0.9.1/dbuild.html#building-a-single-target-project).

see also [[Maintenance]] for a great deal of relevant practical advice

## How do I help maintain the community build?

see [[Maintenance]]

## Where I can talk to someone about this?

Good starting places include:

  * https://gitter.im/scala/contributors
  * https://groups.google.com/forum/#!forum/scala-internals

Of course, we can also talk on issues and pull requests in this repo.

If a Gitter discussion on scala/contributors about the community build gets too detailed and might be distracting to the rest of the room, we can take it to https://gitter.im/scala/community-builds.