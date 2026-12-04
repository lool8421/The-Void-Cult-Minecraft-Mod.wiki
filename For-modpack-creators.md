The mod involves 2 primary methods of configuration. If something does not align with the wiki in the modpack you're playing, this could be because of one of the following things which can be altered::

## Config files

### Portal matter drop rates (server)
- From pearls
- From triggering chorus fruit teleportation
- From enderman teleportation
- From rituals (base and per altar tier)
- From killing mobs (can configure any mob)


### Altar settings (server)
- Base worker capacity
- Worker capacity altar tier
- Worker capacity per nearby crystal
- Altar's crystal detection radius
- Altar's crystal capacity
- Total altar capacity hard cap (overwrites previous caps)
- Item capacity of an altar before rituals fail

### Worker settings (server)
- Cultist work cooldown
- Cultist work duration
- Effigy work cooldown
- Effigy altar slot usage

### World spawn settings (common)
- Default world spawn datapack

## Datapacks

Recipes can be overwritten at `datapack/data/thevoidcult/recipe/`, to remove a recipe just overwrite json file contents with `{}`, alternatively use [recipe generator](https://misode.github.io/recipe/) or any other tool such as KubeJS to create your own recipes.

Ritual loot tables can be changed/overwritten at datapack/data/thevoidcult/loot_table/thevoidcult_rituals/ritual_<sintype>_<tier> (for example: ritual_wrath_1.json). Possible sin types: wrath, greed, gluttony, envy, pride, sloth. Recommended to use the [loot table generator](https://misode.github.io/loot-table/) for this task



If you want to make a mob unaffected by volatile portal matter's violent teleportation, include it in the entity tag: datapack/data/thevoidcult/tags/entity_type/teleport_resistant.json with the following contents:

```
{
  "replace": false,
  "values": [
    "your",
    "mob",
    "list",
    "goes",
    "here"
  ]
}
```
