Long War: Community Edition is a very ambitious project. To help keep it maintainable, it's important to understand and follow the architecture that has been planned for it. Before understanding *that*, you have to know a little bit about XCOM's internals.

## XCOM and the Unreal Engine

XCOM: Enemy Within is built using Unreal Engine 3. Specifically, it was built with UDK version 8916, as was determined years ago by [wghost](https://github.com/wghost), a prolific modder and tools author. LWCE is also built with UDK version 8916, for maximum compatibility.

XCOM can be broadly split into the **tactical game**, **strategy game**, and **shell**. These are three separate Unreal packages (UPKs), and they are loaded and built in the order just enumerated. There are two major consequences of this that we're interested in:

1. The tactical game and the strategy game are, in many ways, two different games, with some glue in the middle to make them work together<sup><a href="#footnote-1">1</a></sup>.
2. The tactical game cannot access any classes which are declared in the strategy game.

<!-- Footnotes -->

<span name="footnote-1">1</span>: If you're interested in why this might be, check out Polygon's article [The Making of XCOM's Jake Solomon](https://www.polygon.com/features/2013/1/31/3928710/making-of-xcoms-jake-solomon-firaxis-sid-meier) for a glimpse of the development process.