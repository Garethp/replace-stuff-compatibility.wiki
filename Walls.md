Walls are a special category of items in Replace Stuff. All Walls can replace all other Walls. To define a list as a list of walls, just add `<isWall>` to your list. For example,

```xml
<Defs>
  <Replace_Stuff_Compatibility.InterchangeableItems MayRequire="kentington.saveourship2">
    <defName>ReplacementMod_SaveOurShip2</defName>
    <replaceLists>
      <li>
        <isWall>true</IsWall>
        <items>
          <li>HullFoamWall</li>
        </items>
      </li>
    </replaceLists>
  </Replace_Stuff_Compatibility.InterchangeableItems>
</Defs>
```

Will add the `HullFoamWall` from Save Our Ship 2 to the list of Rimworld walls allowing it to replace, and be replaced by, all other walls in Rimworld.