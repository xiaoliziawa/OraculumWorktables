# Minecraft 1.21.1 / NeoForge

将 `oraculumworktables_examples.js` 复制到实例的 `kubejs/server_scripts/`，然后执行 `/reload`。文件包含 15 种工作台及标签、工具数据组件和音效示例，每条配方都有固定 ID。

本分支使用 `event.recipes.oraculumworktables`。`secondaryIngredients` 可以省略，也可以设置为 `[]`；普通材料仍不能为空。

1.21.1 的物品数据使用数据组件。附魔书写法为：

```js
Item.of('minecraft:enchanted_book', {
  'minecraft:stored_enchantments': { levels: { 'minecraft:sharpness': 5 } }
})
```

1.20.1 的 `Item.of('minecraft:enchanted_book', '{StoredEnchantments:...}')` 属于旧版 NBT 写法，在 1.21.1 中会报参数转换错误，并中断该事件回调内余下的配方注册。需要数量时使用 `Item.of('minecraft:enchanted_book', 1, { ...组件... })`。

工具支持物品 ID、材料或带数据组件的物品堆叠：

```js
.tools([{ item: 'minecraft:iron_pickaxe', damage: 2 }])
.tools([{ ingredient: { tag: 'minecraft:pickaxes' }, damage: 2 }])
.tools([{
  item: { id: 'minecraft:iron_pickaxe', components: { 'minecraft:custom_name': '{"text":"Hammer"}' } },
  damage: 2,
  matchNbt: true
}])
```

`matchNbt` 在此版本比较数据组件，忽略工具耐久；它保留原字段名称以兼容脚本。

推荐使用原版 1.21.1 结构编写流体和额外产出：

```js
.fluidIngredient({ id: 'minecraft:water', amount: 1000 })
.extraOutput([{ result: { id: 'minecraft:diamond', count: 1 }, chance: 0.5 }])
```

模组也兼容旧示例中的 `.fluidIngredient({ fluid: 'minecraft:water', amount: 1000 })`、`.extraOutput([{ item: 'minecraft:diamond', count: 1, chance: 0.5 }])` 和 `.tools([{ tag: 'minecraft:pickaxes', damage: 2 }])`。输出统一编码为本版本的结构。

通用物品标签使用 `c:`，如 `#c:ingots/iron`、`#c:gems/diamond`；`minecraft:` 标签保持原名。工具示例必须使用工作台可处理的工具，因此裁皮示例使用剪刀。

Copy the script into `kubejs/server_scripts/` and run `/reload`. These examples target Minecraft 1.21.1 with NeoForge and use data components rather than 1.20.1 NBT. Secondary ingredients are optional. Both current recipe JSON and the documented legacy tool/fluid/extra-output forms are supported. Use this branch's examples for this version.
