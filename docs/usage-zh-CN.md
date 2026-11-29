# KTSB Native v0.3.12 使用教程
Skyrim SE 1.5.97 · SKSE 2.0.20

## 一 KTSB 有哪些功能

- 读取键盘、鼠标、手柄按钮和左摇杆。支持双推、四方向序列、回中反推、顺逆时针整圈，以及按住一个输入再按另一个输入。
- 38 条预设规则和 1 个自定义槽位，各有独立的计时 Buff。可调整步骤、单步间隔、总时限、Buff 时长和摇杆灵敏度。
- 开始防御可获得独立防御标记，供反击动画判断。无需挡住攻击，松开后也能在剩余窗口内反击。
- 攻击键可为搓招 Buff 短暂续时，实际出手可消耗标记。独立轻击、重击键可以手动补充。
- 游戏内可编辑规则、保存、重读、清除标记和输入记录。HUD 可显示连招槽位和防御触发提示。
- KTSB 识别输入并给玩家加标记。OAR／DAR 在动作选择时读取标记，具体选择哪段动画由动作包条件决定。

## 二 安装与快速验证

1. 启用 SE 1.5.97 对应的 SKSE、Address Library、dTry Key Utils 和 KTSB。dTry 前置需提供 DtryKeyUtil.dll 和 Keytrace.esp。
2. 在 MO2 右栏让 KeyTraceSequenceBuffNative.esp 排在 Keytrace.esp 之后。已有旧版时可使用更新包保留现有 INI。
3. 安装了 SKSE Menu Framework 3 时，菜单入口为 KeyTraceSequenceBuff → Commands。也可编辑 SKSE/Plugins/KeyTraceSequenceBuffNative.ini。
4. 键盘试 W → 松开 → W，手柄试前推 → 回中 → 前推。HUD 显示「触发连招: WW」即表示 KTSB 已识别。
5. 对应动作已有 OAR／DAR 条件时，先完成手势再按该分支对应的轻击／重击。首次排查时可等 HUD 出现再出手。

## 三 Buff 的出现、续时和消耗

- 默认搓招规则的单步间隔为 0.55 秒，总时限为 1.6 秒，Buff 为 0.8 秒。
- 同一槽位 Buff 尚在时，重复完成指令不会重新触发、刷新时长或再弹提示。攻击消耗或自然到期后可以再触发。不同槽位独立判断。
- 首次识别到的攻击按键会让搓招 Buff 至少保留到按键后的 0.25 秒。原有剩余时间更长时保留原期限。一枚标记的续时机会只有一次。
- preHitFrame、weaponSwing 和 weaponLeftSwing 可消耗已被攻击键锁定的搓招 Buff。动作未发出这些事件时，Buff 会自然到期。
- 防御由 blockStartOut 开窗，默认 0.8 秒。再次进入格挡并收到事件会重新计时。只按攻击不续时，实际出手可消耗。DefenseWindow=0 关闭。
- 搓招与防御 HUD 提示共用 Notify。关掉提示后，标记仍会生效。

## 四 把标记接到动画

### OAR 原生条件
找到目标动作所在的子模组。添加 HasMagicEffect，插件选 KeyTraceSequenceBuffNative.esp，FormID 填下表中的本地 ID，例如 WW 填 A00，防御填 A27。界面如有 Active effects only，勾选。保留原武器、玩家与姿态限制，并用 AND 连接。若两个不同手势都允许同一动作，把两条 HasMagicEffect 放入同一个 OR 组，再与原限制相连。多个分支替换同一动画时，特殊分支优先级需要高于普通回退分支。

### DAR 旧式条件
把动画与 _conditions.txt 放在下方对应的数字优先级目录。数字越大，优先级越高。
meshes/actors/character/animations/DynamicAnimationReplacer/_CustomConditions/<优先级>/

以玩家双推前为例，文件内容如下。防御反击则把 A00 换为 A27。

```text
IsActorBase("Skyrim.esm" | 0x00000007) AND
HasMagicEffect("KeyTraceSequenceBuffNative.esp" | 0x000A00)
```

下表每条 HasMagicEffect 都是可独立复制的条件。按目标动作选其中一条。OAR 可以读取 DAR 旧式目录，OAR 与 DAR 引擎只启用一个。FormID 使用下表的插件本地 MGEF ID，避免复制带当前加载序号的 FE 完整 ID 或使用 SPEL 记录。

## 五 默认槽位与可复制条件

W 前，S 后，A 左，D 右，N 表示左摇杆回中。松开键盘方向键不会产生 N。同向双推需要两次有效推入。顺／逆时针整圈从任意方向开始，沿外缘依次经过中间方向。四方向序列则要求按列出的方向依次输入。


### 双步序列

| 槽位 | 默认输入 | MGEF | DAR 条件 |
| --- | --- | --- | --- |
| `WW` | W W | `0x000A00` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A00)` |
| `SS` | S S | `0x000A01` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A01)` |
| `WS` | W S | `0x000A02` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A02)` |
| `SW` | S W | `0x000A03` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A03)` |
| `AA` | A A | `0x000A04` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A04)` |
| `DD` | D D | `0x000A05` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A05)` |
| `AD` | A D | `0x000A06` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A06)` |
| `DA` | D A | `0x000A07` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A07)` |

### 四步重复序列

| 槽位 | 默认输入 | MGEF | DAR 条件 |
| --- | --- | --- | --- |
| `WW_Repeat` | W W W W | `0x000A08` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A08)` |
| `SS_Repeat` | S S S S | `0x000A09` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A09)` |
| `WS_Repeat` | W S W S | `0x000A0A` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A0A)` |
| `SW_Repeat` | S W S W | `0x000A0B` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A0B)` |
| `AA_Repeat` | A A A A | `0x000A0C` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A0C)` |
| `DD_Repeat` | D D D D | `0x000A0D` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A0D)` |
| `AD_Repeat` | A D A D | `0x000A0E` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A0E)` |
| `DA_Repeat` | D A D A | `0x000A0F` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A0F)` |

### 四方向序列

| 槽位 | 默认输入 | MGEF | DAR 条件 |
| --- | --- | --- | --- |
| `AWDS` | A W D S | `0x000A10` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A10)` |
| `WDSA` | W D S A | `0x000A11` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A11)` |
| `DSAW` | D S A W | `0x000A12` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A12)` |
| `SAWD` | S A W D | `0x000A13` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A13)` |
| `ASDW` | A S D W | `0x000A14` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A14)` |
| `SDWA` | S D W A | `0x000A15` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A15)` |
| `DWAS` | D W A S | `0x000A16` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A16)` |
| `WASD` | W A S D | `0x000A17` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A17)` |

### 组合方向序列

| 槽位 | 默认输入 | MGEF | DAR 条件 |
| --- | --- | --- | --- |
| `WW_AA` | W W A A | `0x000A18` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A18)` |
| `WW_SS` | W W S S | `0x000A19` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A19)` |
| `WS_DA` | W S D A | `0x000A1A` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A1A)` |
| `SW_AD` | S W A D | `0x000A1B` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A1B)` |
| `AA_DD` | A A D D | `0x000A1C` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A1C)` |
| `AD_WS` | A D W S | `0x000A1D` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A1D)` |
| `DA_SW` | D A S W | `0x000A1E` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A1E)` |
| `SS_WW` | S S W W | `0x000A1F` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A1F)` |

### 整圈、回中反推、自定义与防御

| 槽位 | 默认输入 | MGEF | DAR 条件 |
| --- | --- | --- | --- |
| `CircleCW` | CW360，顺时针一圈 | `0x000A20` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A20)` |
| `CircleCCW` | CCW360，逆时针一圈 | `0x000A21` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A21)` |
| `BackForward` | S N W，后 → 回中 → 前 | `0x000A22` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A22)` |
| `ForwardBack` | W N S，前 → 回中 → 后 | `0x000A23` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A23)` |
| `LeftRight` | A N D，左 → 回中 → 右 | `0x000A24` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A24)` |
| `RightLeft` | D N A，右 → 回中 → 左 | `0x000A25` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A25)` |
| `Custom` | 默认留空，配置后才生效 | `0x000A26` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A26)` |
| `DefenseWindow` | 开始格挡并收到 blockStartOut | `0x000A27` | `HasMagicEffect("KeyTraceSequenceBuffNative.esp" \| 0x000A27)` |

## 六 自定义与排查

```ini
[Combos]
Custom=0.55 1.6 0.8 D+P1000
```

前三项依次为单步最大间隔、总时限、标记持续时间，单位为秒；后面是输入步骤。上例要求先保持摇杆右推，再按 Xbox A。K、P、M 分别表示键盘码、手柄按钮码、鼠标码，后接十六进制。N、CW360、CCW360 可作为触发步骤。规则最多 16 步，留空禁用槽位。调整槽位输入后，该槽位的 MGEF ID 保持不变。

短组合的输入仍可作为长组合的前半段。多条规则在同一输入上完成时，步骤和按住条件总量更多的规则优先。连续两次双推可能同时构成一个四步重复序列，优先看 HUD 显示的是哪个槽位。

- 没提示：查 Notify、设备开关、回中阈值、同槽位旧 Buff 和菜单底部的最近输入。
- 有提示但没切动画：查插件名、MGEF ID、目标动画分支、武器条件和优先级。特别快地接攻击可能碰到同帧选招时序。
- 独立重击键不续时：用菜单底部的输入码确认物理键，填进 AttackInputs，多个键码以空格分隔。
- 防御没触发：查 DefenseWindow，松开格挡后再进入防御。动作图必须发出 blockStartOut。
- 需要确认触发链路：设 CombatTrace=1 并重读设置。到 MO2 虚拟 Data 或 Overwrite 查 SKSE/Plugins/KeyTraceSequenceBuffNative.log。armed 表示已生效，attack-pending 表示已锁定，consumed 表示出手消耗，expired 表示到期。

## 参考
- [KTSB v0.3.12](https://github.com/assafsadgmcgb/KeyTraceSequenceBuff-Native/releases/tag/v0.3.12)
- [OAR 作者说明](https://www.nexusmods.com/skyrimspecialedition/mods/92109)
- [DAR 作者说明](https://www.nexusmods.com/skyrimspecialedition/mods/33746)

本文依据 v0.3.12 安装包和源码核对。具体动作包的动画事件和同帧选招，以游戏内表现为准。
