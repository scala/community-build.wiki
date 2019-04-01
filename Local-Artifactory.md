Extracting dependencies from lots of projects, and resolving and retrieving build-time dependencies such as sbt plugins from lots of projects, is inherently slow. If you do a lot of community build work, you'll want to run a local Artifactory to speed it up substantially, especially if your internet connection is slow.

Tutorial for macOS:
  - `brew install artifactory`
  - `brew pin artifactory`


This option is currently under-documented, but here is some advice:

* the Artifactory config to use is `artifactory/artifactory-lightbend.xml`
* that config file is known to work with Artifactory 6.8.2, consider using that exact version (e.g. using `brew pin`)
* on MacOS, installing Artifactory using `brew` works fine

Here's a sample `.sbt/repositories` file:

```[repositories]
  local
  cache-ivy: http://127.0.0.1:8081/artifactory/scala-ci-virtual/, [organisation]/[module]/(scala_[scalaVersion]/)(sbt_[sbtVersion]/)[revision]/[type]s/[artifact](-[classifier]).[ext]
  cache: http://127.0.0.1:8081/artifactory/scala-ci-virtual/```

To require all resolution to go through Artifactory, you also want `SBT_OPTS=-Dsbt.override.build.repos=true`.

You can ask for help in https://gitter.im/scala/community-builds.