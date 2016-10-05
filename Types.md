You can find the sample configuration [here](https://github.com/michael1011/BackPacks/blob/master/src/main/resources/config.yml).

4 types of backpacks are available:

### normal

The normal type is like a chest. You can store your items in it. This backpack requires the option `slots`. This value must be a number and divisible by 9. The `littleBackPack` and the `normalBackPack` in the sample configuration have the type normal.

![sample picture](https://picload.org/image/rdgdcpio/2016-09-11_14.53.30.png)

### ender

Backpacks of the type ender open the enderchest of the player. The type ender doesn't need any special options. The `enderBackPack` in the sample configuration has the type ender.

### crafting

The type crafting is like a crafting table. The type crafting doesn't need any special options. The `craftingBackPack` in the sample configuration has the type crafting.

### furnace

The type furnace is quite cool. It's a portable furnace. But it's smelts things instant and if you want to it needs coal for every smelted thing, fills automatically with coal and you can decide what you want to smelt. It needs one special option:

```
    gui:
      enabled: true
```

If `enabled` is true you can use the options above and if it's false the `defaultOption` values from [furnaceBackPack.yml](https://github.com/michael1011/BackPacks/blob/master/src/main/resources/furnaceBackPack.yml) are the unchangeable settings. The `furnaceBackPack` in the sample configuration has the type furnace.

![sample picture](https://picload.org/image/rdgdcpid/2016-09-11_14.54.14.png)