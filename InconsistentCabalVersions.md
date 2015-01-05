```
Resolving dependencies...
[1 of 1] Compiling Main             ( dist/setup/setup.hs, dist/setup/Main.o )
Linking ./dist/setup/setup ...
Configuring ghc-mod...
Error: Cabal seems to have decided ghc-mod should be built using Cabal version
X.XX.X.X while the `cabal' executable in your PATH was built with Cabal version
Y.YY.Y.Y. This will lead to conflicts when running ghc-mod in any project where
you use this `cabal' executable. Please compile ghc-mod using the same Cabal
version as your `cabal' executable or recompile cabal-install using this version
of the Cabal library. (See
https://github.com/kazu-yamamoto/ghc-mod/wiki/InconsistentCabalVersions)
```

You're probably here because you got a message similar to the example above. If that is so read on.

First you need to know which version of the Glorious Glasgow Haskell Compilation System you're using:

```
$ ghc --version
The Glorious Glasgow Haskell Compilation System, version X.Y.Z
```

We're interested in the major version X.Y:

GHC >= 7.10
===========

```
$ cabal install --constraint "Cabal == Y.YY.Y.Y" ghc-mod
```

Where `Y.YY.Y.Y` is the Cabal version cabal-install (aka. the `cabal' executable) was compiled with. To find this run:
 
```
$ cabal --version
cabal-install version Z.ZZ.Z.Z
using version Y.YY.Y.Y of the Cabal library
```

The `using version Y.YY.Y.Y of the Cabal library` line is where you'll find the right version. 

GHC < 7.10
==========

In this case you have to recompile cabal-install using the version of Cabal GHC shipped with, sorry :(

```
cabal install --constraint "Cabal == Y.YY.Y.Y cabal-install"
```

Where Y.YY.Y.Y is GHC's builtin Cabal version, to find this:

```
$ ghc-pkg --global list | grep Cabal                                   ~ 
    Cabal-Y.YY.Y.Y
```

If you're using ghc-mod with packages which use `Build-Type: Custom` you should probably also unregister all Cabal libraries other than the one that came with GHC otherwise stuff will break too.


You're probably competent enough to filter out the offending instances of Cabal from the output of:
```
 $ ghc-pkg list | grep Cabal
```

What is happening here?
-----------------------

Unfortunately before 7.10 the GHC API library depends on _one_ specific version of the Cabal library, namely the one it shipped with. This means that as soon as a new Cabal library version is released on Hackage for users to install any libraries/programs using the GHC API library (this includes ghc-mod) have to compile against the old version of Cabal because their dependency on `ghc` demands this indirectly.


Please Help me I'm confused
===========================

Just swing by IRC: #ghc-mod on Freenode. Do hang around for a while if no one answers and repeat your question if you still haven't gotten any answer after a day or so. 