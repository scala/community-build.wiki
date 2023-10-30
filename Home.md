## What is this? Why?

See the [README](https://github.com/scala/community-build/blob/2.13.x/README.md).

## Who maintains this?

Primarily the Scala team at Lightbend, with help from the maintainers of the included libraries.

## What projects are included?

as of October 2023, there are **250** repos in the 2.13 build.

## Where does this run?

The community builds run on Scala's
Jenkins-based CI, as documented in the
[scala-jenkins-infra README](https://github.com/scala/scala-jenkins-infra/blob/main/README.md).

Build results are viewable on [scala-ci.typesafe.com](https://scala-ci.typesafe.com).
(For example, see the [2.13.x JDK 11 results](https://scala-ci.typesafe.com/job/scala-2.13.x-jdk11-integrate-community-build/).

## Can I run it against a pull request in scala/scala?

Yes.  Just comment on the PR and ask, and someone on the Scala team
will manually trigger a run for you.  (And if you often need to
trigger such runs, you can ask us for access to trigger runs yourself.)

(How does it work?
[As documented in the scala/scala README](https://github.com/scala/scala/blob/2.13.x/README.md#scala-ci),
every PR results in a new Scala version being published to a special
resolver.  The community build Jenkins is already set up to use that
resolver, so we only need to specify the `version` field in the
Jenkins job parameters.)

## Can I run it locally?

Sure, just clone the repo and `./run`.

It takes a long time. But there are ways to speed it up, or run just a subset. See [[Local runs]].

## What variations of the build exist?

There are currently ten:

| branch name   | JDK version   | Jenkins job |
|---------------|---------------|-------------|
| 2.12.x        | Temurin 8     | [link](https://scala-ci.typesafe.com/job/scala-2.12.x-jdk8-integrate-community-build/) |
| 2.12.x        | Temurin 11    | [link](https://scala-ci.typesafe.com/job/scala-2.12.x-jdk11-integrate-community-build/) |
| 2.12.x        | Temurin 17    | [link](https://scala-ci.typesafe.com/job/scala-2.12.x-jdk17-integrate-community-build/) |
| 2.12.x        | Temurin 21    | [link](https://scala-ci.typesafe.com/job/scala-2.12.x-jdk21-integrate-community-build/) |
| 2.12.x        | OpenJDK 22-ea | [link](https://scala-ci.typesafe.com/job/scala-2.12.x-jdk22-integrate-community-build/) |
| 2.13.x        | Temurin 8     | [link](https://scala-ci.typesafe.com/job/scala-2.13.x-jdk8-integrate-community-build/) |
| 2.13.x        | Temurin 11    | [link](https://scala-ci.typesafe.com/job/scala-2.13.x-jdk11-integrate-community-build/) |
| 2.13.x        | Temurin 17    | [link](https://scala-ci.typesafe.com/job/scala-2.13.x-jdk17-integrate-community-build/) |
| 2.13.x        | Temurin 21    | [link](https://scala-ci.typesafe.com/job/scala-2.13.x-jdk21-integrate-community-build/) |
| 2.13.x        | OpenJDK 22-ea | [link](https://scala-ci.typesafe.com/job/scala-2.13.x-jdk22-integrate-community-build/) |

The 2.12.x build is very nearly frozen. It uses up-to-date Scala SHAs, but we are no longer adding new repos or doing any disruptive version upgrades. (We still advance a few of the project SHAs, but not if doing so requires substantial effort.)

The 2.13.x build is under somewhat more active development, but only somewhat. We will consider additions and/or version bumps on a case-by-case basis, considering the likely cost/benefit.

The `report` script has lists of projects that are known to fail on certain JDK versions only and thus don't prevent the Jenkins outcome from being green.

Further details on these variations is [here](https://github.com/scala/community-build/wiki/Maintenance#branches).

## Is my project eligible?

See [[Eligibility]].

## Is Scala.js or Scala Native supported?

In short, no. It is considered out of scope for the Lightbend team to attempt this.

Of course, many included projects support multiple back ends. That's okay; we just disable the non-JVM portions.

## How do I add my project?

On the `2.13.x` branch (usually), edit `community.conf` and `projs.conf` and add `proj/foo.conf` and submit a PR with the change. (The PR doesn't necessarily need to be fully baked; it can be a starting point for conversation and collaboration.)

The [dbuild documentation](https://lightbend-labs.github.io/dbuild/) might help.

See also [[Maintenance]] for a great deal of relevant practical advice.

## How do I help maintain the community build?

See [[Maintenance]].

## Where I can talk to someone about this?

Good starting places for new folks to ask general questions about this include:

  * the [Discussions tab](https://github.com/scala/community-build/discussions) in this repo
  * the #scala-contributors channel on the [Scala Discord](https://discord.com/invite/scala)
  * https://contributors.scala-lang.org

And of course, we can also talk using issues and pull requests in this repo.
