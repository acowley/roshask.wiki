Creating a Package
===

At a command line, go to a directory on your `ROS_PACKAGE_PATH` where you want to create a new package (which we'll call "MyPackage" for the sake of this example) and run the command,
    roshask create MyPackage std_msgs

to create a new package, named MyPackage, that depends on the `std_msgs` ROS package. The `create` subcommand will prepare a Haskell project using the `cabal` package management system, and a very basic source file in the `src` subdirectory. Please consult the `Examples` directory in the roshask repository for examples of packages and their build systems.

Building a Package
===
The first time you want to build a package that depends on roshask, run the command `roshask dep` in the package directory. This will chase down all the dependencies of your package and generate Haskell code for all the message types defined in those packages. This is quite a fast process, so don't be afraid to run it! Note also that running `rosmake` (or even `rosmake -s`) will also run `roshask dep` before compiling your package.

After this, running `cabal install` will compile any changed files, build any executables described in `MyPackage.cabal`, placing them in the `bin` directory, and build any libraries mentioned in `MyPackage.cabal`, placing them in the `lib` directory.

Working from GHCi
===
GHCi is an interpreter that comes with the GHC compiler. It is an indispensable tool for developing and debugging Haskell programs. After you have built your project the first time, roshask will leave a file called `.ghci` in your package's directory. This file may be used to let GHCi know of the paths needed to build your package (this is mostly for finding message types). From within GHCi, make sure your working directory is your package's root directory (you can change directory in GHCi with the `:cd` command, while `:! pwd` will print the current working directory), then enter the command, `:cmd readFile ".ghci"`. Now GHCi can find all the files needed to run the code in your package. This means you can edit code and load it into GHCi just as you would any other Haskell program.