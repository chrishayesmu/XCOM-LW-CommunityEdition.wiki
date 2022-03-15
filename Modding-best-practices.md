This page is a simple collection of best practices for mod authors.

## Assume nothing

.. and we mean *nothing*. Your mod might be installed alongside a bunch of other mods, and any one of them could be doing weird things you didn't anticipate. For example, maybe your mod changes the prerequisite for Beam Lasers to be Muton Elite Autopsy, presumably because you hate your players. That won't work very well with *my* mod that deletes Beam Lasers altogether.

While some of these situations aren't going to have a graceful way to handle them - how do you change prereqs for something that doesn't exist? - you can at least emit a log noting what happened, and prevent your mod from causing a bunch of errors.

## Use config and localization

One of the best aspects of Long War: Community Edition is that it opens up so many things to configuration through `.ini` files. You should continue that in your own mods. Yes, you could hardcode the requirements and costs for your brand new Foundry tech, but it would hardly cost you anything to put it in config instead. Respect that players may not want to use your mod exactly as you do, and give them control.

## Log often, but not *too* often

You want to use logging in your mod. If someone has a problem, logging is probably how you're going to find it. But be considerate - excessive logging will not only use more disc space and make logs hard to read for everyone else, but if it goes too far, it can hurt the game performance.

Try to follow these simple rules:

* If it's only happening once (e.g. at the start/end of battles, or when loading a save), log freely
* If it's happening repeatedly but irregularly (such as units dying, items being built), keep your logging compact and pertinent
* If it's happening frequently (`Actor.Tick` or moving a unit), don't log unless you absolutely have to

Making your logs too verbose is bad for everybody, yourself included.

## Always log your mod's name

This one is very simple. If you're outputting a log, your mod's name should be in it. No one wants to get bug reports for an error that isn't even originating from their own code. Check out how [LWCE uses macros](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/blob/master/Src/XComLongWarCommunityEdition/globals.uci#L3) to always include our name at the start of every log.