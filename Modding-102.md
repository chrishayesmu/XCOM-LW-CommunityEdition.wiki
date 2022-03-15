So you've followed [Modding 101](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/wiki/Modding-101) and now you have a mod package that builds and loads in the game successfully. What's next?

## Event listeners

The main way that mods interact with the game is by responding to events fired to the [LWCEStrategyListener](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/blob/master/Src/XComLongWarCommunityEdition/Classes/LWCEStrategyListener.uc) and [LWCETacticalListener](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/blob/master/Src/XComLongWarCommunityEdition/Classes/LWCETacticalListener.uc) classes. 