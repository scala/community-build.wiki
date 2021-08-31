Extracting dependencies from lots of projects, and resolving and retrieving dependencies (including build-time dependencies such as sbt plugins) from lots of projects, is inherently slow. If you do a lot of community build work, you may want to run a local Artifactory to speed it up substantially, especially if your internet connection is slow.

## Tutorial for macOS / Homebrew

Fully remove any past homebrew-based installation
  - `brew services stop artifactory`
  - `brew unpin artifactory`
  - `brew rm artifactory`
  - `rm -rf /usr/local/var/artifactory /usr/local/Cellar/artifactory`
    - my experience (most recently in 2019, and also stretching back a ways) is that if you don't do this, the files left behind may prevent a new installation from even being able to start up

Installation
  - `brew install artifactory` (at present (November 2019) this installs 6.13.1, which is known to work with the config in this repository)
  - `brew pin artifactory` (perhaps not really necessary, I like to stay on a known-good version)

`brew services` uses `launchctl`
  - `brew services list`
  - `brew services start artifactory`
  - `launchctl list`

### JDK version problem?

_(not sure if still relevant. as of November 2019, I did not find that I needed it anymore on my vanilla macOS setup. but just in case:)_

If you have Java newer than 8 installed, or no Java installed in the default location (e.g., because you use [jabba](https://github.com/shyiko/jabba)), starting the service may fail. There are various solutions, the easiest is to:
  - edit `/usr/local/opt/artifactory/libexec/bin/artifactory.default`
  - add `export JAVA_HOME=/path/to/jdk8/Contents/Home`

### Configuration

Artifactory's local storage is at `/usr/local/var/artifactory` (to exclude from backup).

Import the config from this repo:
  - `cp artifactory/artifactory-lightbend.xml /usr/local/opt/artifactory/libexec/etc/artifactory.config.import.xml`
  - `brew services restart artifactory`

Edit `~/.sbt/repositories` in the following way:

```
[repositories]
  local
  cache-ivy: http://127.0.0.1:8081/artifactory/scala-ci-virtual/, [organisation]/[module]/(scala_[scalaVersion]/)(sbt_[sbtVersion]/)[revision]/[type]s/[artifact](-[classifier]).[ext]
  cache: http://127.0.0.1:8081/artifactory/scala-ci-virtual/
```

Then, to point dbuild at your local cache:

  - Set the `SBT_OPTS` env var: `export SBT_OPTS=-Dsbt.override.build.repos=true`
  - Make sure to update `resolvers.conf` to point to your local cache. By default it uses the scala-ci.typesafe.com artifactory.

Access the artifactory UI at http://localhost:8081. Username: `admin`, password: `password`. First thing you do, change the admin password!

# Running the build

To use your local Artifactory for the community build, `./run.sh -l` (instead of just `./run.sh`).

# Help?

You can ask for help in https://gitter.im/scala/contributors, or open an issue.
