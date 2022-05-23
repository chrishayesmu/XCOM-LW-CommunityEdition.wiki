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

Assuming you are using the material `LongWarCommunityEdition.GEN_MaterialParents.Master_Materials.CHH_Soldiers`, you'll need to create a `MaterialInterfaceConstant` (MIC) asset in your UPK, and set the LWCE material to be its parent. The name of the MIC does not matter, though XCOM typically prefixes them with `MInst`.

After creating your MIC, the following parameters will be available to you:

| Parameter | Type |  Meaning | Notes |
| --------- | ---- | ------- | ----- |
| Diffuse | Texture2D | The [diffuse color](https://docs.unrealengine.com/udk/Three/MaterialsAndTexturesHome.html) texture for the object.
| Normal | Texture2D | The object's normal map. | Must be imported with Compression Settings set to `TC_Normalmap`.
| Spc_Ems_Ref_Opc | Texture2D | Short for **Specular, Emissive, Reflective, Opacity**, corresponding to the RGBA channels respectively. Note that each channel has various uses that don't fully match their names. See below for details.
| EmsValue | Scalar | The emissive power of the object. This is multiplied by the green channel of `Spc_Ems_Ref_Opc`.
| Reflection_Intensity | Scalar | Not entirely clear. Seems to be used to create a sort of Meld-like effect. Recommended to leave at 0.0 for general use.
| Tinted? | Boolean | If true, this object uses the `CMOD` parameter to apply primary armor tinting. | Overridden by `2 Color Tinted?` if set.
| 2 Color Tinted? | Boolean | If true, this object uses both the `CMOD` and `CMODB` parameters to apply primary and secondary armor tinting, respectively. |

## Mesh/bones/sockets

## Textures

### Diffuse

### Normal

### Spc_Ems_Ref_Opc