```
Resolving dependencies...
[1 of 1] Compiling Main             ( dist/setup/setup.hs, dist/setup/Main.o )
Linking ./dist/setup/setup ...
Configuring ghc-mod...
Error: Cabal seems to have decided ghc-mod should be built using Cabal version X.XX.X.X while the `cabal' executable in your PATH was built with Cabal version Y.YY.Y.Y. This will lead to conflicts when running ghc-mod in any project where you use this `cabal' executable. Please compile ghc-mod using the same Cabal version as your `cabal' executable or recompile cabal-install using this version of the Cabal library. (See https://github.com/kazu-yamamoto/ghc-mod/wiki/InconsistentCabalVersions)
```

You're probably here because you got a message similar to the example above. If that is so I shall explain what is happening here and how to fix it.

TL;DR
=====

```
$ cabal install --constraint "Cabal == Y.YY.Y.Y" ghc-mod
```

Where `Y.YY.Y.Y` is the version of Cabal cabal-install aka. the `cabal' executable was compiled with. To find this run:

```
$ cabal --version
cabal-install version Z.ZZ.Z.Z
using version Y.YY.Y.Y of the Cabal library
```

The `using version Y.YY.Y.Y of the Cabal library` line is where you'll find the right version. 

