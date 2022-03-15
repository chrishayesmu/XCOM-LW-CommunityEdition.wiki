So you've followed [Modding 101](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/wiki/Modding-101) and now you have a mod package that builds and loads in the game successfully. What's next?

## Event listeners

The main way that mods interact with the game is by responding to events fired to the [LWCEStrategyListener](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/blob/master/Src/XComLongWarCommunityEdition/Classes/LWCEStrategyListener.uc) and [LWCETacticalListener](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/blob/master/Src/XComLongWarCommunityEdition/Classes/LWCETacticalListener.uc) classes. These classes have default implementations of methods that do nothing, so you can just implement the events you care about.

When adding an event listener, simply make your own class that extends `LWCEStrategyListener` or `LWCETacticalListener`, then provide that class in the `defaultproperties` block of your `LWCEModBase` main class. LWCE will handle instantiating your listeners as appropriate.

**Note:** for now, listeners are not persisted in save data, nor across the strategy-tactical transition. Persistence for mods will be tackled in future updates.

## Spawning actors

While event listeners are the typical way to interact with the game, the fact is that you're loaded into the engine, and that gives you a lot of power. You can use `Actor.Spawn` and just start adding actors to the level if you want. Of course, some actors need to be spawned in special ways; for example, units should be spawned using `XGPlayer.SpawnUnit`, or they won't have AI or be controllable by the player. Still, this gives you access to do a lot.