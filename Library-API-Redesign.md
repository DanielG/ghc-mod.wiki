# Library API Redesign

This is still completely open, we hope to have discussion over the next while and settle on something concrete.

See also [Things-marginally-related](https://github.com/kazu-yamamoto/ghc-mod/wiki/Things-marginally-related) for inspiration.

## High level design

Right now ghc-mod, at the highest level, provides an entry point of the type (heavily simplified):

`[Either FilePath ModuleName] -> (IORef HscEnv -> IO a) -> IO a`

The first argument is the modules we want to be loaded in the compilation session, the second argument gets passed an HscEnv which contains all the state of a GHC compilation session and ghc-mod essentially just figures out how to get up the GHC compilation session.

All the internal commands are essentially just actions that run in this environment.
