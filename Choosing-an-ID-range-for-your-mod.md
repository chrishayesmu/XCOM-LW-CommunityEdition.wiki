<table>
  <thead>
    <tr>
      <td align="left">
        :warning: <strong>Every mod is required to register an ID range, even if you won't need it.</strong> Make sure to read this page and pick a good one.
      </td>
    </tr>
  </thead>
</table>

## What IDs are we talking about?

Lots of things in the game use an ID which is an enum type. Technologies have an `ETechType` enum, items have `EItemType`, and so on. Enums in Unreal Engine 3 are single bytes, so each of these in the base game is limited to 255 entries.

LWCE rewrites a lot of the game in order to use integer types instead in as many places as possible. Integers are 4 bytes long, giving us 4,294,967,295 distinct values to work with. That's a lot of content!

When we refer to IDs throughout LWCE, we mean these integer IDs, which are used in place of XCOM's enum-based IDs. Every single system which uses identifiers should follow this article. That means technologies, Foundry projects, items, characters, perks, abilities - you name it. 

## ID range rules

Even with such a large space to work in, conflicts are possible if there's no system for partitioning the space. Mods are therefore responsible for choosing an ID space according to the following:

1. ID ranges are assigned in blocks of 10,000 elements.
2. Negative ID values are disallowed.
3. All IDs from 0 to 99999, inclusive, are reserved for LWCE.
4. All IDs from 2,147,000,000 to 2,147,483,647, inclusive, are reserved for LWCE.
5. If for some reason a single block isn't large enough for a mod, mods should extend into the next contiguous block. (Ex: if your block is 1000000 to 1009999, you would extend into 1010000 to 1019999.) You should only violate this if you are aware of a mod that this would conflict with.

## Generating your ID range

Following the rules above, there are 214k valid ID ranges to choose from. Modders should choose a block for themselves using a random number generator, rolling from 10 to 214,599. This number is your **block prefix**. Multiply it by 10000 to get the first ID in your block.

As an example, suppose a random number generator gives you the block prefix **146339**. Then your block extends from 14,633,900,000 to 14,633,909,999.

Once you have your ID block, you need to update your `LWCEModBase` child class with this info, using the `ModIDRange` field. If you don't set this value to a valid block range, LWCE will not load your mod. (For forward compatibility's sake, this applies even to mods that don't intend to add any content that needs an ID.)

## How do I use my ID range?

There's no special trick to it. Once you have an ID range set in your mod class, any new content you add should only use IDs from that range. It makes the most sense to start at the beginning of the range and work upwards, but there's no rule saying you have to.

## Can I re-use IDs for different data types?

Yes, you can use the same ID for two different types without conflict. For example, you can have Foundry project #8292810, and item ID #8292810, and those IDs do not conflict at all.

## Are ID ranges enforced?

Partially. You are required to set a range in your mod, and that range needs to conform to the rules given above. Otherwise, LWCE will decline to load your mod, with an error message in the game log indicating why.

Once your mod is actually loaded, there are no restrictions. This is intentional, so that mods can freely build on top of other mods. For example, maybe Mod X adds a bunch of items which are great, but Mod Y really wants to replace one of them - keeping the same ID which Mod X assigned, for maximum compatibility with *other* mods. We don't want to prevent this from happening, so we don't enforce that.

It's up to mod authors to be good citizens of the larger ecosystem and follow the rules laid out here.

## Do you have any examples?

Why yes, we do! Check out any of our [example mods](https://github.com/chrishayesmu/XCOM-LW-Sample-Mods) to see this system in action.
