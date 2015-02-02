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

You're probably here because you got a message similar to the example above or because someone told you to read this :) If that is so read on.

First you need to know which version of the Glorious Glasgow Haskell Compilation System you're using:

```
$ ghc --version
The Glorious Glasgow Haskell Compilation System, version X.Y.Z
```

We're interested in the major version X.Y:

GHC >= 7.10
===========

To fix Cabal related problems in this case you we need to know the version of Cabal (the library) cabal-install (the `cabal` executable) was compiled with. To find this run:

```
$ cabal --version
cabal-install version Z.ZZ.Z.Z
using version Y.YY.Y.Y of the Cabal library
```
Where the `using version Y.YY.Y.Y of the Cabal library` line is where you'll find the version number we need. 

Now we can recompile ghc-mod using this version of the Cabal library:

```
$ cabal install --constraint "Cabal == Y.YY.Y.Y" ghc-mod
```

If you installed ghc-mod in a sandbox or have some other weird setup please run this in the appropriate environment. (or `goto [Please help me I'm confused](#please-help-me-im-confused)`)

GHC < 7.10
==========

In this case you have to recompile cabal-install using a version of Cabal before 1.22. (See [What is happening here?](#what-is-happening-here) for why)

```
cabal install --constraint "Cabal < 1.22" cabal-install
```

If you're using ghc-mod with packages which use `Build-Type: Custom` you should probably also unregister all versions of Cabal which are later than or equal to 1.22 otherwise stuff will break too.

Filter out the offending instances of Cabal from the output of:
```
 $ ghc-pkg list | grep Cabal
    Cabal-1.18.0.0
    Cabal-1.22.0.0
```

Then use `ghc-pkg unregister` to make ghc forget about these instances.

```
$ ghc-pkg unregister Cabal-1.22.0.0
[...]
```

What is happening here?
-----------------------

Unfortunately before 7.10 the GHC API library depends on _one_ specific version of the Cabal library, namely the one it shipped with. This means that as soon as a new Cabal library version is released on Hackage for users to install any libraries/programs using the GHC API library (this includes ghc-mod) have to compile against the old version of Cabal because their dependency on `ghc` demands this indirectly.

Now the Cabal library has this one very interesting datatype `LocalBuildInfo` which stores all the decisions Cabal made about programs, package versions, configuration flags and what have you during it's *configure* phase. This datatype is very volatile and changed in every major version of Cabal since 1.16. ghc-mod needs some of the information in there to work properly with Cabal projects so we need some way to extract what we need from the on-disk representation of `LocalBuildInfo`.

With past Cabal versions we were able to do this using a dirty hack because we knew the on-disk format was just a *show*'ed `LocalBuildInfo` value. However Cabal-1.22 changed the format of `dist/setup-config` to binary making this hack impossible.

Due to limited maintainer time the only feasible option to support Cabal-1.22 is therefore to require GHC >= 7.10 as that version removed the API library's dependency on Cabal. If you would like to fix this please tell us here: https://github.com/kazu-yamamoto/ghc-mod/issues/417 or on IRC.

Please rest asured that this horrible situation is only temporary and I have a *grand master plan* that should fix all Cabal related problems of this kind. However this plan will require quite some time to implement but I hope to do this during the summer of 2015 so hold tight!

Please help me I'm confused
===========================

Just swing by IRC: #ghc-mod on Freenode. Do hang around for a while if no one answers and repeat your question if you still haven't gotten any answer after a day or so. 