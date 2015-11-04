# Is my project eligible?

You're of course welcome to add any project to the community build and run the build yourself locally. (But this is often not so easy, sadly; see https://github.com/scala/community-builds/issues/163)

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
* Your project must have a stable development branch or tag we can reference.
 * If you have a branch where you never, ever commit changes that break CI, great, we'll track that. Else, we'll just point to a particular tag or SHA. (Which can then be updated from time to time.)
* Your project's tests must not be prone to spurious failures, except rarely.
 * Note that it's really best if we can run your tests. But if we have to disable them and can only check to make sure your code compiles, well, it's better than nothing.

some non-requirements:

* It's fine if you support multiple Scala versions via sbt's cross-building feature, or by branching. dbuild can cope either way.
* It's fine if you only want certain subprojects in your build included.
* It's fine to use any sbt plugin in your build. (We don't build these from source.)

we _don't_ accept:

* sbt plugins, since sbt still uses Scala 2.10
 
### Other requirements

At present, everything in the community build is an established open-source library on which a substantial number of other projects depend (directly or transitively).

In the future, we might broaden the scope, but for now, we cannot accept other kinds of projects.

#### Aww, really?

Sorry, yeah.

You probably have two motives:

1. To help us test new versions of Scala
2. To find out early if a change to Scala breaks your project

Re goal #1: thank you! Your interest and concern is very much appreciated.

But for both goals, you don't really need dbuild. We publish nightly builds of Scala 2.11 and 2.12, so you can just do your testing with those.

It would be marvelous, and we would be grateful, if you used your own preferred CI setup (for example, Travis-CI) to routinely build your own project against the latest nightly builds of Scala 2.11 and/or 2.12. Please let us know (for example, by opening a bug report, or by talking to us on Gitter, the mailing lists, etc) about any suspected regressions that you find.

# Maintaining the community build

This is partly for community build maintainers on the Scala team, and partly for project authors interested in having their projects in the community build and keeping the version included current.

## Background

You'll want to be familiar with the basics of our CI infrastructure, as documented at https://github.com/scala/scala-jenkins-infra/blob/master/doc/overview.md. Most community build maintenance tasks only involve making commits in the scala/community-builds repo, but some types of improvements may require scala/scala-jenkins-infra changes.

## Credentials

You'll need an account on our Jenkins instance (https://scala-ci.typesafe.com) with enough power to start jobs, cancel jobs, and edit configs. (Permanent config changes are made through scala-jenkins-infra, but it's sometimes helpful to make temporary changes on the fly.)

Getting set up to make scala-jenkins-infra is harder; you might wait and see if you; need it. See the doc in that repo.

## dbuild

dbuild is the meta-build-tool that is the foundation of the community build. (It's also used to build Typesafe's [Reactive Platform](https://www.typesafe.com/products/typesafe-reactive-platform).)

You'll need at least a basic grounding in what dbuild is about; so at least skim through the dbuild manual at https://typesafehub.github.io/dbuild/ . If it isn't clear 1) why something like dbuild is needed for this, and 2) basically how dbuild does its job, talk to someone on the Scala or RP teams about it.

## Jenkins

Don't forget to login into Jenkins, or you won't see all of the options that are available. Jenkins is pathologically eager to log you out again, so prepare to find yourself clicking that "login" link many, many times. (Help wanted: find out why that is and fix it?)

There are three community builds: the 2.11.x (JDK6) and 2.11.x-jdk8 (JDK8) builds in the 2.11.x tab in Jenkins, and the 2.12.x build in the 2.12.x tab.

All three community builds run weekly. That's not very often, so when you're actively maintaining the builds, you'll be triggering a lot of runs manually. The "rebuild last" button is handy for this.

Each build has parameters, with an appropriate set of defaults. When manually triggering a build, you'll often want to change some of the following:

* `repo_user`: if you're testing a change in your fork of the community-builds repo, change this from `scala` to your own GitHub user name
* `repo_ref`: your change in your fork is presumably in a feature branch, so put the branch name here
* `scala_ref`: this is a hugely important one for getting rapid feedback on changes you are testing. dbuild caches results from previous runs of the community build, including the results of building Scala itself. Scala takes a long time to build, so if at all possible, you want to use the same Scala again. if you use the default scala-ref (such as e.g. `scala.git#2.11.x`), then if somebody merged a Scala PR onto that branch since your last run, your entire cache of built projects is invalidated (since everything depends on Scala) and your run will take many hours. so unless you actually need to test the latest Scala, look through the log of the last run and search for `scala.git#`, to find the SHA of the Scala commit that was built, then paste it into this setting, so e.g. change `scala.git#2.11.x` to `scala.git#a24ca7fa617cabada82c43d2d6ac354db698d181` or what have you.

Manually aborting a community build through the Jenkins UI doesn't lose any completed and cached builds; so if you have additional changes you want to test, it's OK to abort an existing run and start a new one with your additional changes.

## The three builds

As mentioned already, there are three builds: 2.11.x on JDK6 (`2.11.x` branch in this repo), 2.11.x on JDK8 (`2.11.x-jdk8` branch in this repo), 2.12.x on JDK8 (`2.12.x` branch in this repo).

The more similar the three builds can be kept, the better, because that means less overall maintenance effort.

At present (November 2015), the 2.11.x and 2.11.x-jdk8 builds are nearly identical. The differences are just in projects have dropped support for JDK 6 and/or 7 from their current development branches (Play, Slick, etc).

The 2.12.x build is rather different; it was assembled hastily in order for 2.12.0-M2 to get some testing. See https://github.com/scala/community-builds/issues/158 for further discussion.

We manually merge commits from `2.11.x` to `2.11.x-jdk8` and from there to `2.12.x`. There isn't any schedule or automation for this, it's just something we do when we remember to. 

Scala 2.11.x is now largely in maintenance mode, so there is less and less need to work on the 2.11.x builds and we should shift efforts to 2.12.x over time. However, it's often easier to test and troubleshoot build upgrades in a 2.11.x context, so for any given improvement, you might choose to decide to try it in 2.11.x first, and move it to 2.12.x later if you are successful. (And if you do that, the 2.11.x builds might as well get the change too.)

Over time, perhaps our strategy w/r/t the multiple builds will shift. It's worth a re-think from time to time.

Both 2.11 builds run on jenkins-worker-behemoth-1 only; the 2.12 build runs on jenkins-worker-behemoth-2 only. They are assigned to particular behemoths to get the greatest advantage of dbuild's build caching.

## Quality standard

You'll want to look over the issues in https://github.com/scala/community-builds/issues to get an idea of what shortcomings currently exist. The community build is capable of absorbing a practically unlimited amount of time and effort if you let it, so it's often necessary to make cost/benefit tradeoffs between getting things right and getting them "good enough".

In an ideal world:

* every significant Typesafe/EPFL library would be included
* every popular third-party open-source Scala library would be included
    * and perhaps also some important Scala codebases that aren't themselves libraries
* every included project would be tracked from a recent yet stable branch
* every time we forked a project to make it work, we would notify the maintainers and make sure they incorporate the needed changes, so we can eliminate the fork and go back to tracking a branch
* every included project's test suite would be run

and so on. In practice, counterexamples are abundant.

Regardless, as long as we include lots of projects, with lots of code, in reasonably recent versions, we're doing pretty well. We're not trying to provide the entire Scala community with CI.

## Local runs?

There is some brief advice on this in the README in this repo and some further notes at https://github.com/scala/community-builds/issues/162. The performance issues outlined in https://github.com/scala/community-builds/issues/152 mean that running dbuild locally may be unsatisfying, especially if you don't set up a local Artifactory repo first, but perhaps still unsatisfying even if you do. Go the Jenkins route first and get familiar with that as it's usually more practical.

## Scala and sbt versions

Every so often, check to see if we're using the latest Scala and the latest sbt to do extractions and builds, and bump the versions if not.  Use `git grep` to find all the places that need to be updated.

## Troubleshooting

What typically goes wrong with the community build?

### Build times out

Over time, the builds get slower: as we add more projects, as the projects themselves grow, as we add more resolvers to the config file, etc.

In PRs such as https://github.com/scala/scala-jenkins-infra/pull/129 we try to set the timeouts high enough so that the builds will normally pass, but low enough so that if builds start taking abnormally long, we are made aware of it, and are forced to make a conscious decision about whether to just increase the timeouts again, or try to figure out whether there's some performance problem we ought to tackle directly. (On the subject of performance, see especially https://github.com/scala/community-builds/issues/152.)

If a build does time out, usually you can just run it again with the `scala_ref` pegged to the same SHA as the failed run, and the new run will finish much faster thanks to dbuild's caching.

### Servers run out of disk space

Keep an occasional (weekly?) eye on the free space numbers at https://scala-ci.typesafe.com/computer/. (You need to be logged in to Jenkins to see the numbers. Use "Launch slave agent" to fire up the behemoths if needed.)

It is normal for disk usage to creep up slowly over time, and eventually a behemoth will need cache clearing, but if we're running out of disk space more than very occasionally, the root cause should be found and fixed.

### Upstream changes cause regression

As you'll see in common.conf, we actively track current development branches of many projects, so if a build fails, the cause isn't always your last change to the build config. It might just be because some project's code changed since the last time you built and tested it.

In response, you can either:

* continue tracking but add something to `common.conf` to address the problem (e.g. by disabling a subproject, changing the build settings, etc.)
* freeze at an older rev (perhaps also forking to make a needed change)
    * when depending on an old rev it's better to depend on a version tag than a raw SHA
    * if you fork, include in your comment what the fork point was and why; be nice to future you and future maintainers

### Project's tests are flaky

We encourage upstream maintainers not to leave intermittently failing tests in their suites, but it happens sometimes. Try to report the problem upstream.

If you must disable tests, try to do it just for an offending subproject, if there is one, rather than the whole build.

### Project includes an unnecessary or unstable subproject

Some people's builds are a grab bag of stable vs unstable, official vs experimental stuff. If a failure can be isolated to a particular subproject, and if other people don't depend on it, you can just skip it (see examples in `common.conf`).

### Project's branch isn't stable enough to track

If a particular project regresses often, it may be worth contacting the project maintainer and asking (or just looking for yourself on GitHub) if there's a less volatile branch we could track. We're not trying to provide the entire Scala community with CI, after all.

### Project's build is too picky

e.g., they might be using `-Xfatal-warnings`. It's rarely worth the effort to maintain that high a standard in the context of the community build.

or the build might be picky about Scala version numbers and get confused by the weird version numbers dbuild uses, which look like `2.11.8-dbuildx0440b2caf5dc5207f7d67789880cb0d0d9ac47c2`

or the build might be sensitive to sbt version. normally we use the latest sbt version to build everything, but that might fail for certain projects. `common.conf` has examples of how to force a lower sbt version for a certain project

### Missing resolver

If a dependency of a project's build definition (typically an sbt plugin, or a library that plugin depends on) can't be found, you'll need to add a resolver to the list near the top of `common.conf`.

You might also need to add a resolver if a project has a binary Java dependency that isn't on Maven Central.

### Version conflicts

It's often possible to resolve a version incompatibility by forking a project and patching its source a little bit. If that happens, try to contribute the change upstream, so your fork won't be needed anymore.

It's difficult to know in advance whether upgrading library A will trigger a cascade of upgrades and regressions. Sometimes upgrades multiply, problems multiply, and you end up stuck. If you fail, tell the story of your failed attempt in a ticket, in case someone wants to try again eventually.

If an intractable version conflict occurs, the build may need to split into multiple spaces. See next section.

### Spaces

We try to use dbuild's "spaces" feature as little as possible, since it makes the build configuration a lot harder to understand and troubleshoot, and it increases build times.

Currently (November 2015) both 2.11.x builds build everything in one space.  2.12.x uses two spaces in order to accommodate different versions of Specs2, but that may no longer be necessary (see https://github.com/scala/community-builds/issues/157).

### Binary dependencies

If some project is needed as a dependency but building it from source is too difficult or annoying, consider adding it as a binary dependency.  dbuild supports this.  As of November 2015 we aren't using this feature for anything, but maybe we should be.

## General advice

### Don't trust old forks

We used to built sbt plugins too, not just libraries, and a lot of projects got forked in that era for reasons that no longer apply now that plugins and other build-definition dependencies are all binary.

### Get help from project maintainers

It's not your job to troubleshoot every failure yourself. Open a ticket, paste in relevant section of the error log (with a link to the full log on Jenkins), @-mention the maintainer, and ask for their help. It's their code, so they'll probably spot the problem faster, and usually maintainers are happy to be included in the community build and happy to help.

### Talk to the dbuild and RP teams

Toni, Eugene, etc. They know more about dbuild, sbt, resolvers, Artifactory, etc than you ever will.

### Be patient

The community build is important, but it is almost never urgent. It's fine if it takes a while for something to gets fixed: because you're waiting for a project maintainer, because you're waiting for slow builds to finish, because a change needs multiple rounds of testing to get right, etc. It's common for this to drag on for days and weeks. It's fine, all three builds don't need to be completely green 100% of the time. The community build is a moving target.

### Leave bread crumbs

When you fix an issue, leave clues for future-you by including the error message in the commit comment. And if an error message seems mysterious, look for it in `git log`, a previous maintainer might have seen it before and left clues for you.

### Pretend you're the main character of "Memento"

Every Jenkins run begins with extracting the dependencies of all of the projects, even if none of them need to be rebuilt. This takes 10 minutes, which is too long and sit and watch, so inevitably you'll start working on something else. And actually getting feedback on the change you made might take 30 minutes, or an hour, or 8+ hours if everything has to be rebuilt! By the time you get back to it, it's easy to forget what you were even doing.

It's tempting to maintain mental flow by keeping a tight watch on your builds, but doing so is a huge waste of time. It's better to always write down everything you're thinking and doing as you go, so it's never too costly to set the community build aside while you wait for results. Get something else done, and once your results are in, if you have good notes on where you were, it won't be that hard to reconstruct your mental state and figure out what your next move is.

It's basically the same advice as "leave bread crumbs", but you're leaving the crumbs for yourself in 10 minutes or 1 hour or 1 day, not just some other sad sack months or years later.

### Test multiple changes at once?

Don't just tackle one open ticket, considering tackling 3 or 4 at once, at least if you're reasonably confident the changes are independent and won't interfere with each other. A test run can take a long time, so why not maximize the amount of information you get from each run?

Experts only! This is definitely bad advice at least some of the time.

### Perhaps a project is more trouble than it's worth

Just because a project was in at one time doesn't mean we need to keep it forever. Keep cost/benefit in mind.
