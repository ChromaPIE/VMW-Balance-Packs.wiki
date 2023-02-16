很多人问我 VMW BalancePacks 怎么用，我就在这里简简单单“解释”一下。

开始之前，我得提一嘴。Balance Packs（发布的第一个 Alpha 版本）的功能相当有限。

***

你只能对以下的属性进行修改：
  - `enabled`：是否启用指定枪械。
  - `recoil`：枪械的后座力。
  - `damage`：枪械能够造成的伤害。
 
诸如 `FireRate`、`GravityVelocity`、`PelletsPerShot`、`MaxShots` 一类的东西还是只能用 PWEM（Panda's WeaponEditor Mod）来修改。

眼下我不会更新 PWEM 的 3.0 版本。别问了，求求了。

***

**所以从哪儿开始呢？**

首先你需要确认示例模板是否已经生成。启动游戏，进入一个单人模式世界并执行 `/balancepack` 命令，这会在 `%appdata%/.minecraft/balancepacks` 路径下生成一份名为 `default_pack.json` 的文件。这份文件也就是一个“示例”，或者说 balancepack 文件的 “模板”。

去阅读一下。现在的任务就是了解它是怎么一回事。

***

**默认的 pack 看起来应该是这样的：**
```json
{
  "packName": "default",
  "version": "1.0",
  "packManagerVersion": "1.0",
  "globalParameters": {
    "damageMultiplier": 1.0,
    "recoilMultiplier": 1.0
  },
  "gunConfigurations": [
    {
      "name": "exampleWeapon",
      "enabled": true,
      "damage": 8.0,
      "recoil": 1.0
    }
  ],
  "categoryConfigurations": [
    {
      "group": "LONG_RANGE_RIFLES",
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "SHOTGUN",
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "HEAVY",
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "RIFLES",
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "NONE",
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    },
    {
      "group": "SIDEARM",
      "damageMultiplier": 1.0,
      "recoilMultiplier": 1.0
    }
  ]
}
```