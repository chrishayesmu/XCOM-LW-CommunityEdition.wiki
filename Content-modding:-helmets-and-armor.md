<table>
  <thead>
    <tr>
      <td align="left">
        :memo: While this page is titled "helmets and armor", currently only helmets are described here. In principle, armor uses the same material and should be very similar, but this has not been verified.
      </td>
    </tr>
  </thead>
</table>

## Material

Your parent material **must be named** `CHH_Soldiers`. The game looks for this name, and won't use your material if it doesn't match. Note that you don't *have* to use the `CHH_Soldiers` material included in `LongWarCommunityEdition.upk`; you're welcome to create your own material. Just make sure the name is right. If you do make your own material, pay special attention to the `CMOD` and `CMODB` material parameters described below.

Assuming you are using the material `LongWarCommunityEdition.GEN_MaterialParents.Master_Materials.CHH_Soldiers`, you'll need to create a `MaterialInterfaceConstant` asset in your UPK, and set the LWCE material to be its parent. The name of the MIC does not matter, though XCOM typically prefixes them with `MInst`.

## Mesh/bones/sockets

## Textures