# Writing a Publisher and a Subscriber

Perhaps the most useful place to start is in the creation of two Nodes connected by a Topic that allows the *Publisher* Node to send messages to the *Subscriber* Node. This example may be found in the `Examples/PubSub` directory. The `PubSub` package was originally created using the command line `roshask create PubSub std_msgs` which creates a package named `PubSub` in the current directory with a dependency on the `std_msgs` ROS package. Before compiling the `PubSub` package, the command `roshask dep` should be executed in the `PubSub` directory to ensure that Haskell types have been generated for all the message types defined in packages `PubSub` depends on (in this case, `std_msgs`). This step will also be run during a `rosmake`, but if you are using `cabal install` to build your roshask package, then you can use `roshask dep` whenever you install a new version of roshask or are depending on a package or stack you haven't used before.

**Note:** This tutorial is aimed at programmers already somewhat familiar with Haskell, and aims to be specific regarding Haskell idioms and terminology. It is not an introduction to the relevant Haskell concepts. For that, please consult a tutorial such as [[Learn You a Haskell|http://learnyouahaskell.com/]].

---

##Publisher

Let's look at the entire source code for the publisher Node, which we have named `Talker`, before breaking it down into pieces. The purpose of this Node is to publish a string message containing the current time at 1 second intervals.

```haskell
  module Talker (main) where
  import Data.Time.Clock (getCurrentTime)
  import Ros.Node
  import Ros.Topic (unfold)
  import qualified Ros.Std_msgs.String as S
  
  sayHello :: IO (Topic IO S.String)
  sayHello = toTopic `fmap` rateLimiter 1 getCurrentTime
    where toTopic = fmap (S.String . ("Hello world " ++) . show) . unfold
  
  main = runNode "talker" $ advertise "chatter" =<< liftIO sayHello
```

The first line specifies the name of the module we are defining, `Talker`, and defines an explicit export list specifying which identifiers should be visible outside this module. Since this is designed to be an executable program, we must export a `main` value, or indicate which value should be used as `main` in the `.cabal` file for our package. Note that Haskell module names must begin with a capital letter and must be the same as the file name in which they are saved.

The rest of the first section imports library components we will be using. We will `import Ros.Node` in all roshask nodes, as it provides many of the most commonly needed features for constructing a ROS Node.

Our ultimate goal is to produce a stream of string messages. The `String` ROS message type is defined in the `std_msgs` ROS package, so we import the corresponding Haskell module using the syntax `import qualified Ros.Std_msgs.String as S`. Note that ROS package and stack names have their first character capitalized in roshask to match up with Haskell syntax requirements. We imported the `Ros.Std_msgs.String` module `qualified` in order to avoid name collisions with other data types. If we didn't import the module qualified, we would have a conflict with the standard Haskell `String` type. In general, qualified imports are good style as they signal to any reader of your code that a particular identifier is not one from the standard library (called the Prelude in Haskell), but instead was brought into scope by an `import` statement with a particular qualified name.

The "stream" that we are producing will, in roshask terminology, be a value of type `Topic IO S.String`. This value indicates an infinite stream of `S.String` values, each produced by an action in the `IO` monad. If you are not too familiar with Haskell, you can just use `IO` as the first parameter to the `Topic` type constructor and not worry about it. It signifies that some input/output action is associated with this `Topic`'s production of values.

```haskell
  sayHello :: IO (Topic IO S.String)
```

Within the scope of our Haskell code, we are giving the action that produces our `Topic` the name `sayHello`. This is how we can refer to it elsewhere, much like a variable in any programming language. We first give a type signature for `sayHello` to make it clear to readers what we are doing, and so that the type checker can confirm that we have created the type of value we set out to define. We are returning our `Topic` in the `IO` monad because we want to limit its rate using `rateLimiter`, which is itself a function that returns a value in the `IO` monad.

```haskell
  sayHello = toTopic `fmap` rateLimiter 1 getCurrentTime
    where toTopic = fmap (S.String . ("Hello world " ++) . show) . unfold
```

The main building block of our `Topic` is the Haskell `getCurrentTime` action which we imported from the `Data.Time.Clock` module up in the import section. This value has the type `IO UTCTime`, which means that we can run this action in the `IO` monad to produce a value whose type is `UTCTime`. We want to run this action repeatedly at 1Hz,  so we use the `rateLimiter` combinator exported by `Ros.Node`. This function has the type `Double -> IO a -> IO (IO a)`, and returns an action that runs the given action (the second parameter) no faster than the rate given by the first parameter (expressed in Hz). What this all means is that the expression `rateLimiter 1 getCurrentTime` has the type `IO (IO UTCTime)` which isn't quite the type we want `sayHello` to have. Specifically, we have something inside the `IO` monad, but it is an `IO UTCTime` when we want a `Topic IO S.String`. To convert the `IO UTCTime` value into a `Topic IO S.String` value, we write an auxiliary function `toTopic` and lift it into the outer `IO` monad using `fmap`. 

The `toTopic` auxiliary function is defined as the composition of two parts. First, it turns any `IO a` value it is given into a value of type `Topic IO a` using the `unfold` function from the `Ros.Topic` module. That value is then fed into the second part of the composition, which lifts another little function into the `Topic IO` structure, again using the `fmap` function. This usage of `fmap` is applying its first argument to every value produced by the `Topic` it is given. In this case, we are feeding it a `Topic IO UTCTime` produced by the `unfold` function, and the function we are applying to every value has the type `UTCTime -> S.String`. 

This last helper function is not given a name, but instead defined as the composition of three parts:

1. convert the `UTCTime` value into its Haskell `String` representation using `show`
2. prepend the message with the string `"Hello world"`
3. construct an `S.String` value by feeding a Haskell `String` to the `S.String` data constructor

Since this function is applied to every value produced by the `Topic` created by the `unfold` function, the `toTopic` function itself produces a value of type `Topic IO S.String`, just as required. 

```haskell
  main = runNode "talker" $ advertise "chatter" =<< liftIO sayHello
```

The final part of constructing a ROS Node is setting up the plumbing: what is our Node's public name, what Topics do we subscribe to, and what Topics do we advertise. We run a Node using the `runNode` function, whose first argument is the public name of the Node. The second argument to `runNode` is a value in the `Node` monad that defines the Topic connections. Our `"talker"` Node doesn't subscribe to any Topics, but it does advertise our `sayHello` Topic with the name `"chatter"`. The `advertise` function takes the name of the Topic to advertise and the Topic itself before returning a unit value in the `Node` monad. Remember that while `sayHello` does produce a `Topic IO S.String`, this `Topic` is produced in the `IO` monad due to the use of the `rateLimiter` function. We need to unwrap the `Topic` from its `IO` wrapper, which is done with the `liftIO` function, here used at the type `IO a -> Node a`. So the expression `advertise "chatter" =<< liftIO sayHello` can be read right-to-left as lifting the `Topic` produced by `sayHello` into the `Node` monad, and feeding it into the second argument of the `advertise` function. 

That completes the Publisher node definition. As usual, explaining all the details of a short Haskell program has taken many words. To see how the `talker` executable is built, see `Examples/PubSub/PubSub.cabal`. To try it yourself, run `cabal install` in the `PubSub` directory, and run `bin/talker` after starting a ROS master server.

---

##Subscriber

The subscriber node, which we have named `Listener`, subscribes to the `"chatter"` Topic, and prints every message it receives.

```haskell
  module Listener (main) where
  import Ros.Node
  import qualified Ros.Std_msgs.String as S

  showMsg :: S.String -> IO ()
  showMsg = putStrLn . ("I heard " ++) . S._data

  main = runNode "listener" $ runHandler showMsg =<< subscribe "chatter"
```

The first section of this module is much like that of `Talker`, above. Please refer there for more information.

This Node applies the function `showMsg` to every value produced by the Topic we get as a result of the `subscribe "chatter"` expression. Since our `showMsg` function doesn't return anything, we use the `runHandler` function to apply our function to each value from the `"chatter"` Topic because all we  are interested in are the side effects of those applications (i.e. the printed messages).