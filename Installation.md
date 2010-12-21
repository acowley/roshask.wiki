1. Install ROS
=========================
Note that you won't need a fully compiled [ROS](http://www.ros.org) installation if you will be working with a ROS master server on another computer. The only required parts are the various `.msg` files from the standard library and any stacks you may want to use, as well as the environment variable settings for `ROS_HOME` and `ROS_PACKAGE_PATH`. However, the `roshask create` command calls out to `roscreate-pkg` which requires a working Python installation.

In practice, this means that many of the dependencies needed for building ROS (mainly those on the C++ side of things) are not needed for a machine that will be primarily (or solely) using roshask as the client library. This is handy for using a Mac OS X or Window machine to do roshask development while a target Linux platform is running the ROS master server you want to work with (e.g. a robot running Linux).

2. Install Haskell
=========================
Installing the [Haskell Platform](http://hackage.haskell.org/platform/) will get you the [GHC](http://www.haskell.org/ghc/) compiler and a suite of commonly-used packages. The most important package is [cabal-install](http://hackage.haskell.org/package/cabal-install), which provides the `cabal` executable used to install other packages. If you just install the GHC compiler, then you can download the cabal-install source package from its [page](http://hackage.haskell.org/package/cabal-install) on [hackage](http://hackage.haskell.org/packages/archive/pkg-list.html), and, if running a Unix-like operating system, run the `bootstrap.sh` shell script it provides to get started installing Haskell packages.

3. Install roshask
=========================
If installing roshask from source, run the command `cabal install` from the roshask source directory (the directory containing the `roshask.cabal` file). This will download all the dependencies, compile them, and install them such that GHC can find them. This may take a while on a new GHC installation as roshask depends on a lot of other packages!