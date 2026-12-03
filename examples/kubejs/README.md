# Minecraft 1.20.1 / Forge

将 `oraculumworktables_examples.js` 复制到实例的 `kubejs/server_scripts/`，然后执行 `/reload`。文件包含 15 种工作台及标签、工具 NBT 和音效示例，每条配方都有固定 ID。

本分支使用 `event.recipes.oraculum_worktables`，附魔书使用 1.20.1 的 NBT 写法：

```js
Item.of('minecraft:enchanted_book', '{StoredEnchantments:[{id:"minecraft:sharpness",lvl:5s}]}')
```

`secondaryIngredients` 可以省略，也可以设置为 `[]`；有副材料时使用 `.secondaryIngredients(['minecraft:copper_ingot'])`。通用标签使用 `forge:`，如 `#forge:ingots/iron`，不要直接复制 1.21.1 分支的数据组件或 `c:` 标签写法。

工具必须能够被工作台处理，裁皮示例使用剪刀。流体和额外产出格式如下：

```js
.tools([{ item: 'minecraft:iron_pickaxe', damage: 2 }])
.fluidIngredient({ fluid: 'minecraft:water', amount: 1000 })
.extraOutput([{ item: 'minecraft:diamond', count: 1, chance: 0.5 }])
```

Copy the script into `kubejs/server_scripts/` and run `/reload`. These examples target Minecraft 1.20.1 with Forge. This branch uses the `oraculum_worktables` namespace, NBT item data and `forge:` common tags. Use the separate 1.21.1 branch's examples for NeoForge.
