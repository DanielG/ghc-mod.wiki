# Installing the ghc-mod program

## Using the <code>cabal</code> tool

The recommended way to install `ghc-mod` is using `cabal`, you can also install
it using `stack`, see
[Installing the ghc-mod program using Stack](#installing-the-ghc-mod-program-using-stack). 

To install the `ghc-mod` program simply run the following command in your home
directory:

```
$ cabal install ghc-mod
```

This will install the `ghc-mod` package and place the `ghc-mod` executable into
`~/.cabal/bin` which you might have to [add to your `PATH`](#adding-cabalbin-to-the-path-environment-variable) depending on the
frontend you are going to use.

If you would rather use [Stack](https://github.com/commercialhaskell/stack) see here: [Installing the ghc-mod Program using Stack](#installing-the-ghc-mod-program-using-stack)

## Using the <code>stack</code> tool

There are two ways to install ghc-mod with Stack:

  - Global installation
  - Per project installation

The basic procedure is mostly the same for both but slightly different. The
basic command looks like this:

```
stack --resolver=nightly install ghc-mod
```

Note: The [`--resolver=nightly`](https://www.stackage.org//nightly-2015-12-11/package/ghc-mod-5.4.0.0) is needed until ghc-mod lands in the next Stackage LTS
release, as of December 2015 this is not the case yet.

### Global installation

First a few words of caution: Since Stack manages and pins GHC versions per
project you need to make sure the ghc-mod you compiled as part of a global
installation is linked against the same version of GHC as the project otherwise
you will most likely get errors looking like this: [`readPackageDb: inappropriate type`](https://github.com/DanielG/ghc-mod/wiki#readpackagedb-inappropriate-type).

Simply run the above command in your _home directory_. This will install ghc-mod
into `~/.stack/snapshots/*/nightly-*/*/bin/` and also copy the executables to
`~/.local/bin` which you will want to [add to your `PATH`](#adding-cabalbin-to-the-path-environment-variable).

### Per project installation

(Note: This is untested)

Run the following command in your _project directory_:

```
stack --resolver=nightly install ghc-mod --no-copy-bins
```

This will install ghc-mod into `<project directory>/.stack-work/install/*/nightly-*/*/bin/`.

Doing this has the advantage that you build ghc-mod with whatever GHC version your project is using but your frontend either has to support finding ghc-mod in `.stack-work/` or you have to play around with `PATH`.

Once
[Support switching GHC versions without recompiling ghc-mod, #615](https://github.com/DanielG/ghc-mod/issues/615)
is fixed this should not be required anymore.

(See also: https://git.gnu.io/snowdrift/snowdrift/blob/master/TEXTEDITORS.md)


## Adding .cabal/bin to the PATH environment variable

How to do this varies with the platform you are using, see below.

### GNU/Linux

On GNU/Linux the best way to do this is via `.profile`. This file gets sourced
([shell terminology](https://en.wikipedia.org/wiki/Source_(command))) before
your desktop session is executed and thus any environment variables set in there
will propagate down to everything run in your session.

By adding something like the following to `~/.profile` you can extend
`PATH` to include `~/.cabal/bin`:

```
# set PATH so it includes Cabals's bin directory if it exists
if [ -d "$HOME/.cabal/bin" ] ; then
    PATH="$HOME/.cabal/bin:$PATH"
fi
```

### Mac OS X (with root)

Unfortunately the beautiful `.profile` trick does not work on OSX since their
desktop sessions do not source environment variables from any place that can be
easily altered for a single user.

So we have to resort to a more crude method that requires super user
priviledges, unless you'd rather not do that in which case see below.

You can add something like the following to `/etc/launchd.conf`:

```
setenv PATH /usr/bin:/bin:/usr/local/bin:<home directory>/.cabal/bin
```

Replace `<home directory>` with the output of running `echo $HOME` in your shell.

Once you modified this file you'll have to reboot for the changes to take
effect.

See http://serverfault.com/a/277034 .

### Mac OS X (without root)

You can also add the PATH setting to all applications where you are likely to
need it seperately. Usually this is going to be your `$EDITOR` and your
`$SHELL`:

#### Emacs (OSX)

In Emacs you can add the following to your `.emacs` configuration [Emacs Manual, The Emacs Initialization File](http://www.gnu.org/software/emacs/manual/html_node/emacs/Init-File.html):

```
(setenv "PATH" (concat (getenv "PATH") ":" (getenv "HOME") "/.cabal/bin"))
(setq exec-path (append exec-path '((concat (getenv "HOME") "/.cabal/bin"))))
```

Note that here you have to modify both the `PATH` environment variable and the
regular `exec-path` variable. Emacs initializes `exec-path` with the contents of
`PATH` on startup but doesn't sync them afterwards so when you use the
systemwide `PATH` approach you don't need to bother with that.

#### Vim (OSX)

In your [`.vimrc`](http://vimdoc.sourceforge.net/htmldoc/starting.html#vimrc), or in some file sourced from there, you can use [`let`](http://vimdoc.sourceforge.net/htmldoc/eval.html#:let-$) to add to your path:

```
let $PATH .= (":" . $HOME . "/.cabal/bin")
```

#### Shell (OSX)

Here you can do exactly what we do in the Linux case above but you have to be
aware that `.profile` is only evaluated by the shell and not your desktop
environment. So any environment variables you change in there will only apply to
programs started in a shell.

(Note: inlined from [above](#gnulinux))

By adding something like the following to `~/.profile` you can extend
`PATH` to include `~/.cabal/bin`:

```
# set PATH so it includes Cabals's bin directory if it exists
if [ -d "$HOME/.cabal/bin" ] ; then
    PATH="$HOME/.cabal/bin:$PATH"
fi
```
