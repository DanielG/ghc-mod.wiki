# Making Haskell Even More Fun
[![Build Status](https://travis-ci.org/kazu-yamamoto/ghc-mod.png)](https://travis-ci.org/kazu-yamamoto/ghc-mod)

&lt;project mission statement goes here&gt;

ghc-mod is different things depending on who you ask so I have to ask, who are
you?

<pre>
<code>
case you of
  Haskell Tooling Developer -> <a href="#using-ghc-mod-as-a-library">Using ghc-mod as a library</a>
  Haskell IDE Developer     -> <a href="#using-ghc-mod-as-a-backend-program">Using ghc-mod as a backend program</a>
  Haskell Developer         -> <a href="#using-ghc-mod-in-a-development-environment">Using ghc-mod in a development environment</a>
</code>
</pre>

## Using ghc-mod in a Development Environment<a name="haskell-dev"></a>

To use `ghc-mod` in your development environment of choice you need two things:

  - The `ghc-mod` program from the Cabal package of the same name
  - A ghc-mod frontend to integrate it into your development environment

### Installing the ghc-mod Program

To install the `ghc-mod` program simply run the following command in your home
directory:

```
cabal install ghc-mod
```

If you would rather use [Stack](https://github.com/commercialhaskell/stack) see here: [Installing the ghc-mod Program using Stack]()

This will place the `ghc-mod` executable into `~/.cabal/bin` which you might
have to [add to your `PATH`]() depending on frontend you are going to use.

#### Adding .cabal/bin to the PATH environment variable

#### Installing the ghc-mod Program using Stack

There are two ways to install ghc-mod with Stack:

  - Global installation
  - Per project installation

First a few words of caution: Since Stack manages and pins GHC versions per
project you need to make sure the ghc-mod you compiled as part of a global
installation is linked against the same version of GHC as the project otherwise
you will most likely get errors looking like this: [`readPackageDb: inappropriate type`](https://github.com/kazu-yamamoto/ghc-mod/wiki#readpackagedb-inappropriate-type).


##### Global installation

Simply run the following command in your home directory:

```
stack --resolver=nightly install ghc-mod
```

TODO: mention just using lts when that's ready

This will install ghc-mod into `~/.stack/snapshots/x86_64-linux/nightly-*/*/bin/`

The [`--resolver=nightly`](https://www.stackage.org/nightly-2015-10-15/package/ghc-mod-5.4.0.0) is needed until ghc-mod lands in the next Stackage LTS
release.

##### Per project installation

https://git.gnu.io/snowdrift/snowdrift/blob/master/TEXTEDITORS.md

### Frontend specific installation instructions

#### Emacs (native frontend)

```elisp
(require 'package)
(add-to-list 'package-archives
         '("melpa" . "http://melpa-stable.milkbox.net/packages/"))
(package-initialize)
```

```elisp
;; (add-to-list 'load-path "<wherever>/ghc-mod/elisp") ; if you didn't use ELPA
;; (setq ghc-debug t) ; enable debug logging
(autoload 'ghc-init "ghc" nil t)
(autoload 'ghc-debug "ghc" nil t)
(add-hook 'haskell-mode-hook (lambda () (ghc-init)))
```

### Vim (ghcmod-vim)

https://github.com/eagletmt/ghcmod-vim
https://github.com/eagletmt/neco-ghc

### Atom (ide-haskell+haskell-ghc-mod)

https://atom.io/packages/ide-haskell
https://github.com/atom-haskell/ide-haskell

https://atom.io/packages/haskell-ghc-mod
https://github.com/atom-haskell/haskell-ghc-mod



## Using ghc-mod as a Backend Program<a name="ide-dev"></a>

## Using ghc-mod as a Library<a name="tool-dev"></a>

Internally ghc-mod uses the Glasgow Haskell Compilers's API to implement most of
it's functionality.

In order to provide a hassle free experience to users ghc-mod tries hard to
automatically, and correctly, detect and if needed tweak the environment GHC
needs. It also handles some of the more cumbersome parts of getting a working
compiler session up and running.

This functionality can be very useful to all kinds of Haskell development tools
therefore want to expose all the useful abstractions ghc-mod provides.

Right now the ghc-mod API is pretty messy a result major internal rewrites and
reorganization coupled with too little time for cleanups. We would like to make
a cut during v6.0 or so and completely re-do the API but we need more input from
downstream tool writers to do that properly, see [Library API Redesign](Library-API-Redesign.md).

Right now tools like Alanz's [The Haskell Refactorer (HaRe)](https://github.com/alanz/HaRe)
and [mote](https://github.com/imeckler/mote) use this environment handling so
they can concentrate on their core functionality instead of worrying about
environments.

API "documentation" is here:
[http://hackage.haskell.org/package/ghc-mod-5.4.0.0/docs/Language-Haskell-GhcMod.html](hackage
docs).


# OLD STUFF
## Using the stable version

The Emacs front-end is available from
[*stable* MELPA](http://melpa-stable.milkbox.net/). This package should
always be compatible with the latest version of ghc-mod from hackage.

To use stable *stable* MELPA add this to your `.emacs`:

```elisp
(require 'package)
(add-to-list 'package-archives
	     '("melpa" . "http://melpa-stable.milkbox.net/packages/"))
(package-initialize)
```

With this configuration you can install the Emacs front end from MELPA (the
package is called `ghc` there, not `ghc-mod`) and install the
`ghc-mod`/`ghc-modi` binaries from hackage by doing:

```shell
% cabal update && cabal install ghc-mod
```

### Nix & NixOS

`ghc-mod` works fine for users of Nix who follow a recent version of the
package database such as the `nixos-15.09` or `nixos-unstable` channel. Just
include the package `ghc-mod` into your `ghcWithPackages` environment like any
other library. The [Nixpkgs Haskell User's
Guide](http://hydra.nixos.org/job/nixpkgs/trunk/manual/latest/download-by-type/doc/manual#users-guide-to-the-haskell-infrastructure)
covers this subject in great detail.

## Using the development version

The easiest way to hack on ghc-mod is compile it, then add `dist/build/ghc-mod`
and `dist/build/ghc-modi` to your `PATH` and add the `elisp/` directory to your
Emacs `load-path`.

Make sure you're not using the MELPA version of `ghc.el` otherwise you might get
all sorts of nasty conflicts.


## Custom ghc-mod cradle

To customize the package databases used by `ghc-mod`, put a file called `ghc-mod.package-db-stack` beside the `.cabal` file with the following syntax:

```
temp directory root
package db 1
...
package db n
```

each package database line is either a *path* to a package database, or `global` or `user`.

## IRC

If you have any problems, suggestions, comments swing by
[\#ghc-mod (web client)](https://kiwiirc.com/client/irc.freenode.org/ghc-mod) on
Freenode. If you're reporting a bug please also create an issue
[here](https://github.com/kazu-yamamoto/ghc-mod/issues) so we have a way to contact
you if you don't have time to stay.

Do hang around for a while if no one answers and repeat your question if you
still haven't gotten any answer after a day or so. You're most likely to get an
answer during the day in GMT+1.
