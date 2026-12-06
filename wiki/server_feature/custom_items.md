<style>
.custom-items-page {
  max-width: 920px;
  margin: 2rem auto;
  padding: 0 18px;
  font-family: system-ui, -apple-system, sans-serif;
}
.custom-items-page h1 {
  text-align: center;
  font-size: 36px;
  font-weight: 800;
  margin: 2.5rem 0 2rem;
  background: linear-gradient(120deg, #06b6d4, #10b981);
  -webkit-background-clip: text;
  color: transparent;
  letter-spacing: 1px;
}
.custom-items-page h2 {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 22px;
  font-weight: 700;
  margin: 2.5rem 0 1rem;
  padding: 12px 18px;
  border-left: 6px solid #10b981;
  background: linear-gradient(90deg, rgba(16,185,129,0.1), transparent);
  border-radius: 0 12px 12px 0;
  color: var(--vp-c-text-1);
}
.custom-items-page h2 img {
  width: 32px;
  height: 32px;
  flex: none;
  image-rendering: pixelated;
}
.custom-items-page p {
  line-height: 1.9;
}
.custom-items-page img[alt$="演示"] {
  display: block;
  max-width: 100%;
  margin: 1rem 0;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(6,182,212,0.08);
}
.recipe-title {
  margin: 1.25rem 0 0.5rem;
  font-weight: 600;
  color: #06b6d4;
}
.recipe-grid {
  display: grid;
  grid-template-columns: repeat(3, 64px);
  grid-template-rows: repeat(3, 64px);
  gap: 6px;
  width: max-content;
  margin: 0.75rem 0 1.25rem;
}
.recipe-slot {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  border: 1px solid rgba(6,182,212,0.18);
  border-radius: 10px;
  background: rgba(6,182,212,0.05);
  padding: 4px;
}
.recipe-slot.empty {
  border-style: dashed;
  border-color: rgba(6,182,212,0.1);
  background: transparent;
}
.recipe-slot img {
  width: 28px;
  height: 28px;
  image-rendering: pixelated;
}
.recipe-slot small {
  font-size: 10px;
  line-height: 1.1;
  color: var(--vp-c-text-2);
  text-align: center;
}
.recipe-line {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  margin: 0.75rem 0 1.25rem;
}
.recipe-plus,
.recipe-arrow {
  font-weight: 700;
  color: #06b6d4;
}
</style>

<div class="custom-items-page">

# 自定义物品

以下物品为服务器自定义内容。物品贴图需要启用服务器物品材质包才能显示，说明见 [资源下载](https://www.endlesspixel.cn/downloads/resource-packs)。

::: warning
服务器禁用传送功能，传送卷轴及相关基础物品不在可用物品范围内。
:::

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/golden_sickle.png" alt="镰刀图标" width="32" /> 镰刀（Sickle）

![镰刀演示](https://oddlama.github.io/vane/assets/gifs/sickle.gif)

有大片田地时，可以制作镰刀来收割更大面积。镰刀有各种材料变体，其中金镰刀最好；木材和石头最差，收割半径也最小。

<p class="recipe-title">合成配方（以金镰刀为例，其它材质把金锭换成对应材料）</p>
<div class="recipe-grid">
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/gold_ingot.png" alt="金锭" /><small>金锭</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/gold_ingot.png" alt="金锭" /><small>金锭</small></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/gold_ingot.png" alt="金锭" /><small>金锭</small></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/stick.png" alt="木棍" /><small>木棍</small></span>
  <span class="recipe-slot empty"></span>
</div>

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/file.png" alt="锉刀图标" width="32" /> 锉刀（File）

制作一把锉刀，可以改变墙体、围栏、玻璃窗等各个接缝，以及楼梯的形状。

<p class="recipe-title">合成配方</p>
<div class="recipe-grid">
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/iron_ingot.png" alt="铁锭" /><small>铁锭</small></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/stick.png" alt="木棍" /><small>木棍</small></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
</div>

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/trowel.png" alt="抹刀图标" width="32" /> 抹刀（Trowel）

![抹刀演示](https://oddlama.github.io/vane/assets/gifs/trowel.gif)

想用渐变来建造吗？制作一把抹刀，拯救自己免于 RSI。右键点击另一个方块时，抹刀会从快捷栏中随机放置一个方块。

在背包中右键点击抹刀，可以更改“馈送来源”，也就是它取用方块时选择的背包行。可以选择任意背包行或快捷栏。

<p class="recipe-title">合成配方</p>
<div class="recipe-grid">
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/stick.png" alt="木棍" /><small>木棍</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/iron_ingot.png" alt="铁锭" /><small>铁锭</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/iron_ingot.png" alt="铁锭" /><small>铁锭</small></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot empty"></span>
</div>

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/north_compass_16.png" alt="北罗盘图标" width="32" /> 北罗盘（North Compass）

真正的指南针会做指南针通常做的事：指向北方。制作它的世界决定了它运作的世界。

<p class="recipe-title">合成配方</p>
<div class="recipe-grid">
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/copper_ingot.png" alt="铜锭" /><small>铜锭</small></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/copper_ingot.png" alt="铜锭" /><small>铜锭</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/redstone.png" alt="红石粉" /><small>红石粉</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/copper_ingot.png" alt="铜锭" /><small>铜锭</small></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/copper_ingot.png" alt="铜锭" /><small>铜锭</small></span>
  <span class="recipe-slot empty"></span>
</div>

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/slime_bucket.png" alt="史莱姆桶图标" width="32" /> 史莱姆桶（Slime Bucket）

![史莱姆桶演示](https://oddlama.github.io/vane/assets/gifs/slime_bucket.gif)

用桶右键点击小史莱姆，就能把它放进去。它通常会保持安静，但如果你身处史莱姆区块，它会在桶里跳动。右键点击方块即可把史莱姆重新放回世界，也可以用它替代黏液球。

相关素材取自 Quark Mod（@Vazkii），已获书面许可，使用署名-非商业-相同方式分享 3.0 授权。

<p class="recipe-title">获取方式</p>
<p>没有合成配方。手持桶右键点击小史莱姆即可获得。</p>

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/pouch.png" alt="小袋图标" width="32" /> 小袋（Pouch）

为什么捆绑包这么没用？这里有一个更实用的早期游戏小袋。拿在手中右键点击即可打开；也可以手持物品右键点击小袋，把物品直接放进去。

<p class="recipe-title">合成配方</p>
<div class="recipe-grid">
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/string.png" alt="线" /><small>线</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/rabbit_hide.png" alt="兔子皮" /><small>兔子皮</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/string.png" alt="线" /><small>线</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/rabbit_hide.png" alt="兔子皮" /><small>兔子皮</small></span>
  <span class="recipe-slot empty"></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/rabbit_hide.png" alt="兔子皮" /><small>兔子皮</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/rabbit_hide.png" alt="兔子皮" /><small>兔子皮</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/rabbit_hide.png" alt="兔子皮" /><small>兔子皮</small></span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/rabbit_hide.png" alt="兔子皮" /><small>兔子皮</small></span>
</div>

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/backpack.png" alt="背包图标" width="32" /> 背包（Backpack）

小袋和潜影盒之后更自然的背包扩容方案，代价是不能像潜影盒那样放进世界里。

<p class="recipe-title">锻造配方</p>
<div class="recipe-line">
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft_special/netherite_upgrade_smithing_template.png" alt="下界合金升级模板" /><small>下界合金升级模板</small></span>
  <span class="recipe-plus">+</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft_special/shulker_box.png" alt="潜影盒" /><small>潜影盒</small></span>
  <span class="recipe-plus">+</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft_special/leather_chestplate.png" alt="皮革胸甲" /><small>皮革胸甲</small></span>
  <span class="recipe-arrow">→</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/vane-trifles/items/backpack.png" alt="背包" /><small>背包</small></span>
</div>

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/medium_xp_bottle.png" alt="经验瓶图标" width="32" /> 经验瓶（XP Bottles）

把经验保存在经验瓶里。制作一个空瓶后右键点击即可灌装；灌装时会损失一小部分经验，但之后可以再利用这些经验。

<p class="recipe-title">合成配方（空经验瓶）</p>
<div class="recipe-line">
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/experience_bottle.png" alt="经验瓶" /><small>经验瓶</small></span>
  <span class="recipe-plus">+</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/glass_bottle.png" alt="玻璃瓶" /><small>玻璃瓶</small></span>
  <span class="recipe-plus">+</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/gold_nugget.png" alt="金粒" /><small>金粒</small></span>
  <span class="recipe-arrow">→</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/vane-trifles/items/empty_xp_bottle.png" alt="空经验瓶" /><small>空经验瓶</small></span>
</div>

## <img src="https://oddlama.github.io/vane/assets/vane-trifles/items/reinforced_elytra.png" alt="下界合金鞘翅图标" width="32" /> 下界合金鞘翅（Netherite Elytra）

下界合金鞘翅结合了鞘翅的飞行特性与盔甲的良好防御。

<p class="recipe-title">锻造配方</p>
<div class="recipe-line">
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft_special/netherite_upgrade_smithing_template.png" alt="下界合金升级模板" /><small>下界合金升级模板</small></span>
  <span class="recipe-plus">+</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/elytra.png" alt="鞘翅" /><small>鞘翅</small></span>
  <span class="recipe-plus">+</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/minecraft/textures/item/netherite_ingot.png" alt="下界合金锭" /><small>下界合金锭</small></span>
  <span class="recipe-arrow">→</span>
  <span class="recipe-slot"><img src="https://oddlama.github.io/vane/assets/vane-trifles/items/reinforced_elytra.png" alt="下界合金鞘翅" /><small>下界合金鞘翅</small></span>
</div>

</div>
