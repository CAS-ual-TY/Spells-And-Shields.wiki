# Json Formats

Json formats are explained here. The basics of Json are not shown, there are enough tutorials you can find on Google. Json Arrays may always be empty unless otherwise stated.

## Spell Trees

### Tree Base

**Format:**
```jsonc
{
  "id": "<UUID>",
  "title": Component,
  "icon_spell": "<Spell ID>",
  "requirements": [ Requirement ],
  "root": Node
}
```

**Elements:**
- `id`: A universally unique identifier for the spell tree. May not conflict with other spell trees. To generate UUIDs use this tool: [https://www.uuidgenerator.net/](https://www.uuidgenerator.net/)
- `title`: Minecraft component. Can be plain text or translatable (with lang key in the lang file, eg. en\_us). Look at examples or check out the wiki page: [https://minecraft.fandom.com/wiki/Raw_JSON_text_format](https://minecraft.fandom.com/wiki/Raw_JSON_text_format)
- `icon_spell`: The spell used for the tree tab icon. The spell does not have to be part of the tree.
- `requirements`: The requirements a player must pass to be able to have access to and see the spell tree tab.
- `root`: Root node (spell) of the tree. Deeper nodes are children of the root node.

### Node

**Format:**
```jsonc
{
  "spell": "<Spell ID>",
  "levelCost": Integer,
  "requirements": [ Requirement ],
  "children": [ Node ]
}
```

**Elements:**
- `spell`: The spell of this node.
- `levelCost`: The amount of experience levels required to and consumed when learning this spell.
- `requirements`: Requirements the player must pass in addition to the level cost to be able to learn this spell.
- `children`: Any amount of children nodes deeper in the tree.

### Requirement

**Format:**
```jsonc
{
  "type": "<Requirement ID>",
  ...
}
```

**Elements:**
- `type`: The requirement.
- `...`: Additional requirement settings.