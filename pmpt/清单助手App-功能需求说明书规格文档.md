# 清单助手 Android App — 功能与逻辑规格文档

> 用途：本文档完整描述「清单助手」Android App 的产品需求、数据结构、交互逻辑、默认清单数据、界面规范与构建方式。下次可仅凭本文档从零重新生成等价 App（无需参考旧代码）。
>
> 版本：数据格式 v3 ｜ 应用包名 `com.leon.checklist_app` ｜ 应用名称「清单助手」

---

## 1. 产品定位与核心需求

用于执行**多步骤、多行动项**的事务（出门、搬家、断舍离、离家检查等），按清单逐项确认，避免遗漏。

必须支持的能力：

1. 创建清单（含名称 + 可选说明），可编辑、复制、删除
2. 添加项目，项目包含**名称 + 备注 + 所属分组**
3. 搜索项目（首页跨清单搜索 + 清单内搜索）
4. 调节项目排序（拖动 + 箭头微调，分组内独立）
5. 确认完成项目（勾选 + 完成态样式 + 实时进度）
6. 一键重置本清单全部项目为未完成
7. 删除清单或删除项目时**必须逐字输入名称确认**，防止误删
8. 内置两张默认清单：「出门清单」（79 项）与「极简生活清单」（50 项）
9. 数据本地持久化，覆盖安装时自动迁移且保留用户勾选状态

---

## 2. 技术栈与工程结构

### 2.1 技术选型

| 项目 | 选择 | 说明 |
|---|---|---|
| 框架 | Flutter（Material 3，Dart SDK >=2.17 <3.0，实测 Flutter 3.0.x） | 单页原生 Android APK，无需网络 |
| 第三方依赖 | **零插件依赖**（仅 `flutter`、`cupertino_icons`、`flutter_test`、`flutter_lints`） | 保证一次编译成功；存储通过 MethodChannel 调用原生 |
| Android 配置 | `compileSdkVersion 33` / `targetSdkVersion 33` / Kotlin / Gradle 7.4 | `minSdkVersion` 使用 Flutter 默认值（flutter.minSdkVersion，对应 Android 5.0+） |
| 存储 | App 私有目录 `filesDir/checklist_data.json` | UTF-8 JSON，原子写入（先写 `.tmp` 再 rename） |
| 签名 | 初期使用 `signingConfigs.debug`（调试签名） | 同签名可覆盖安装并保留数据；上架需替换正式签名 |

### 2.2 文件职责划分

```
checklist_app/
├── lib/
│   ├── main.dart             # 入口：初始化 Store、MaterialApp 主题与路由首页
│   ├── models.dart           # 数据模型、默认清单数据、ChecklistStore 状态管理、Storage 持久化与迁移
│   ├── home_screen.dart      # 首页：清单卡片列表、跨清单全局搜索、新建/编辑/复制/删除清单入口
│   ├── checklist_screen.dart # 清单详情页：进度卡、组内搜索、筛选、分组折叠、排序、项目行与操作
│   └── dialogs.dart          # 4 类弹窗：清单表单、项目表单、普通确认、输入名称确认删除
├── android/app/src/main/
│   ├── AndroidManifest.xml   # 应用名「清单助手」、图标、MainActivity
│   ├── kotlin/com/leon/checklist_app/MainActivity.kt  # MethodChannel 提供 getFilesDir
│   └── res/mipmap-*/ic_launcher.png                    # 自绘清单图标（5 种密度）
├── android/app/build.gradle  # applicationId、SDK 版本、debug 签名
├── android/gradle/wrapper/gradle-wrapper.properties    # 指向 Gradle 7.4（建议腾讯云镜像）
└── test/
    ├── widget_test.dart      # 数据模型与迁移单测
    └── app_flow_test.dart    # UI 交互流程测试（需 mock MethodChannel）
```

### 2.3 原生通道（MainActivity.kt）

仅一个方法，零权限申请：

- Channel 名：`com.leon.checklist_app/storage`
- 方法 `getFilesDir` → 返回 `filesDir.absolutePath`（String）
- 其他方法返回 `notImplemented`

Dart 侧测试中通过 `MethodChannel('com.leon.checklist_app/storage').setMockMethodCallHandler` 指向临时目录即可脱离原生运行 UI 测试。

---

## 3. 数据模型与持久化

### 3.1 模型定义

```dart
class ChecklistItem {
  String id;      // 唯一 ID
  String name;    // 项目名称（必填，trim）
  String note;    // 备注（可选，trim；默认清单中用于放「推荐放的位置」）
  bool done;      // 是否完成
  String group;   // 分组名；为空时显示层当作「未分组」
}

class Checklist {
  String id;
  String name;            // 清单名称
  String description;     // 说明（可选）
  List<ChecklistItem> items; // 顺序即显示顺序，分组内序号由此推导
  DateTime createdAt;

  int get doneCount => items.where((e) => e.done).length;
  int get totalCount => items.length;
  double get progress => totalCount == 0 ? 0 : doneCount / totalCount;
  List<String> get groups; // 按 items 中首次出现顺序去重返回分组名，空 group 映射为「未分组」
}
```

### 3.2 ID 生成规则（重要）

快速批量创建默认条目时若仅用时间戳会碰撞，导致排序列表 `GlobalKey` 冲突。必须使用**时间戳 + 进程内自增序号**：

```dart
int _idSeq = 0;
String newId() {
  final now = DateTime.now();
  _idSeq += 1;
  return '${now.microsecondsSinceEpoch}_$_idSeq';
}
```

### 3.3 存储格式与版本迁移

文件名 `checklist_data.json`，结构：

```json
{
  "version": 3,
  "checklists": [ /* Checklist.toJson() 数组 */ ]
}
```

- 兼容读取旧版**裸数组格式**（视为 version 1）。
- `Storage.load()` 流程：
  1. 文件不存在 → 创建 `defaultTripChecklist()` + `defaultMinimalLifeChecklist()`，保存并返回；
  2. 解析 `version` 与 `checklists`；
  3. `version < 2` 且不含「极简生活清单」→ 追加 `defaultMinimalLifeChecklist()`；
  4. `version < 3` 且含「极简生活清单」→ 用 `upgradeMinimalLifeChecklist(old)` 升级；
  5. 结果为空 → 回填两张默认清单；
  6. 调用 `save(result)` 落盘（将版本写为 3），返回。
- 解析异常时兜底返回两张默认清单，不阻塞启动。
- `save` 采用 `.tmp` 临时文件 + 删除旧文件 + rename 的原子写；失败静默忽略，不阻塞 UI。

**v2 → v3 升级策略 `upgradeMinimalLifeChecklist(old)`**：

- 以最新 `minimalLifeRows`（50 项）的顺序、名称、位置为准重建项目列表；
- 按 `分组|名称` 建立旧 `done` 映射，保留勾选状态；
- 名称变更映射：`牙刷杯毛巾 → 牙刷牙膏杯子毛巾`、`手机 → 手机手表`（仅限极简生活清单）；
- 旧清单中用户自行添加、不在最新默认列表中的项目，追加到末尾并保留其 `done`；
- 沿用旧清单的 `id`、`name`、`description`、`createdAt`；
- 因每次 `load` 都会把版本写回 3，升级只执行一次。

### 3.4 状态管理 `ChecklistStore extends ChangeNotifier`

所有变更走 `_commit()`：`notifyListeners()` + 异步 `Storage.save(_checklists)`。界面用 `AnimatedBuilder(animation: store, ...)` 刷新。

| 方法 | 行为 |
|---|---|
| `init()` | 调用 `Storage.load()` 并通知刷新 |
| `find(id)` | 按 ID 查找清单 |
| `addChecklist(name, description)` | **插入到列表第 0 位**（新清单排最前） |
| `updateChecklist(id, name, description)` | 改名称与说明，trim |
| `duplicateChecklist(id)` | 名称加「（副本）」，插在原清单后一位；复制全部项目但 `done` 全部置 false，项目重新生成 ID |
| `deleteChecklist(id)` | 移除清单 |
| `addItem(checklistId, item)` | 追加到 `items` 末尾 |
| `updateItem(checklistId, itemId, name, note, group)` | 原地更新 |
| `deleteItem(checklistId, itemId)` | 移除项目 |
| `toggleItem(checklistId, itemId)` | 切换 `done` |
| `resetChecklist(checklistId)` | 本清单所有项目 `done = false` |
| `reorderInGroup(checklistId, group, oldGroupIndex, newGroupIndex)` | 只在该分组占据的索引槽位内重排，其他分组位置不变 |
| `moveItemInGroup(checklistId, itemId, delta)` | 组内上移 `-1` / 下移 `+1`，边界不动作 |

---

## 4. 功能规格与交互逻辑

### 4.1 首页（HomeScreen）

- **正常态 AppBar**：标题「清单助手」；右侧搜索图标、加号图标（新建清单）。
- **搜索态 AppBar**：返回箭头 + 自动聚焦输入框（提示「搜索所有清单中的项目或备注」）+ 清空按钮；搜索态隐藏悬浮按钮。
- **悬浮按钮**：`FloatingActionButton.extended`，图标 +「新建清单」。
- **清单卡片**（点击整卡进入详情）：
  - 左侧 40×40 圆角图标块：全部完成时绿色 `check_circle_outline`，否则主色 `format_list_numbered`；
  - 名称（17px 粗体）+ 单行省略的说明（12px）；
  - 右上角三点菜单：`编辑名称/说明`、`复制清单`、`删除清单`；
  - 进度条 + `已完成数/总数 · 百分比%`；
  - 分组标签 `Wrap`：每个分组显示 `分组名 该组已完成/该组总数`。
- **跨清单全局搜索**：遍历所有清单的所有项目，命中条件为 `项目名称 / 备注 / 分组名 / 所属清单名` 任一包含关键词（不区分大小写）。结果行显示复选框（可直接勾选，带轻震动）、名称（完成加删除线）、备注（最多 2 行）、`清单名 · 分组名`；点行跳转到对应清单详情并携带搜索词。空关键词提示「输入关键词搜索项目名称、备注或分组」，无结果提示「没有找到与「X」相关的项目」。
- **空状态**：「还没有清单，点右下角新建一个吧」。

### 4.2 清单详情页（ChecklistScreen）

- **AppBar**：两行标题（清单名 17px 粗体 + `已完成数/总数 已完成` 11px）；右上角菜单 `编辑清单名称/说明`、`复制清单`、`删除清单`（删除需输入名称确认，成功后 `Navigator.pop`）。若清单已被删除，显示「清单不存在 / 该清单已被删除」。
- **进度卡片**：
  - 大号完成数（28px 粗体）+ `/ 总数`（16px）+ 百分比或「全部完成 ✓」；全部完成时数字与进度条转绿 `#059669 / #10B981`；
  - 右侧「重置全部」按钮；
  - 圆角进度条 `LinearProgressIndicator`（minHeight 8）。
- **重置全部逻辑**：若无已完成项，SnackBar 提示「当前没有已完成的项目」；否则弹普通确认框「将「X」中 N 个已完成的项目全部恢复为未完成？」，确认后重置并 SnackBar「已重置全部项目为未完成」。
- **清单内搜索框**：提示「搜索本项目名称或备注」，匹配名称 / 备注 / 分组（不区分大小写）。
- **筛选芯片**：`全部` / `未完成` / `已完成`（`ChoiceChip`）；筛选中时右侧显示「筛选中」小字。
- **排序提示**：非筛选状态下显示「长按把手拖动，或用箭头调整顺序」。
- **分组与行构建**：
  - 分组名按 `Checklist.groups` 首次出现顺序；搜索时仅保留「分组名命中」或「组内有项目命中」的分组；
  - 分组标题显示展开/收起箭头 + 组名 + `该组已完成/该组总数`，点击切换折叠；筛选状态下折叠失效（强制展开）；
  - 每个项目行显示**组内独立序号**（从 1 开始；筛选状态下序号仍为原始组内位置，便于定位）；
  - 筛选状态用普通 `ListView.builder`；非筛选状态用**整页单一 `ReorderableListView.builder`**；
  - 行结构：左侧「序号 + 拖动把手」（`ReorderableDragStartListener` 仅在非筛选时启用）→ 复选框 → 名称（15px，完成态加删除线并变灰）+ 备注（12px，最多 2 行省略，灰色）→ 上移/下移箭头按钮（组内首/尾项对应按钮禁用）→ 三点菜单（`编辑名称/备注/分组`、`删除项目`）；行之间 0.6px 细分割线，组内首尾圆角 16。
  - 点击项目名称/备注区域直接进入编辑项目弹窗。
- **排序逻辑**：
  - 拖动：`onReorder` 中先按 `if (newIndex > oldIndex) newIndex -= 1` 修正，若源是分组标题则忽略；把全局行索引换算为同分组内的 `from/to`，再调用 `reorderInGroup`；成功后 `HapticFeedback.selectionClick()`；
  - 拖动和箭头都**严格限定同一分组内**，不跨组，各组编号各自独立。
- **添加项目按钮**：悬浮按钮「添加项目」；默认分组取第一个未折叠的分组（否则第一组）；表单可选已有分组或「+ 新分组」；添加后自动展开目标分组。
- **勾选反馈**：`HapticFeedback.lightImpact()` + 立即持久化。

### 4.3 弹窗规格（dialogs.dart）

| 弹窗 | 字段 / 行为 |
|---|---|
| `showChecklistDialog` | 「清单名称」（必填校验，自动聚焦）+「说明（可选）」2 行；确认文案「创建」或「保存」 |
| `showItemDialog` | 「项目名称」（必填）+「备注（可选）」3 行 + 所属分组 `ChoiceChip` 列表（含「未分组」与「+ 新分组」，新建分组时显示输入框）；编辑态额外有红色「删除」按钮，返回 `{'__delete__': '1'}` 触发输入名称确认删除 |
| `showConfirmDialog` | 普通二次确认，用于「重置全部项目」；`danger` 参数为 true 时按钮红色 |
| `showDeleteByNameDialog` | **高风险删除保护**，详见 4.4 |

### 4.4 删除保护（必须实现）

所有 4 处删除入口统一调用 `showDeleteByNameDialog`：
1. 首页清单卡片菜单 → 删除清单
2. 清单详情页菜单 → 删除清单
3. 项目行菜单 → 删除项目
4. 编辑项目弹窗中的「删除」→ 删除项目

弹窗规则：
- 标题「删除清单」或「删除项目」；
- 提示「此操作不可恢复。请输入下方完整名称以确认删除：」，并以高亮框展示**待删除的完整名称**；
- 删除清单时附加提示「将同时删除其全部 N 个项目。」；
- 输入框逐字比对 `v.trim() == name.trim()`，不一致时 `errorText: '名称不一致'`，「确认删除」按钮禁用；
- 输入一致后按钮可用，或按键盘「完成」直接确认；
- 弹窗需封装为独立 `StatefulWidget` 自管理 `TextEditingController` 生命周期（不要在 `showDialog` 外部 dispose 控制器，否则关闭动画期间会抛 `deactivated widget's ancestor` 异常）。

### 4.5 反馈与持久化时机

- 所有 Store 写操作立即 `notifyListeners()` 并异步写 JSON，重启不丢失；
- 勾选：`lightImpact`；排序完成：`selectionClick`；
- 创建清单、复制清单、重置全部、空重置提示均使用 SnackBar。

---

## 5. 完整默认清单数据（重建时原样录入）

### 5.1 「出门清单」——79 项，3 组

`description`: `出发前确认 · 行李物品 · 离家关闭检查`；项目备注均为空。

**出发前确认（9 项）**

1. 门锁充电
2. 手机，耳机，手表充电
3. 确认票日期时间，T几
4. 提前40分钟停止值机
5. 提前20分钟停止登机
6. 安检托运安检登机近1小时
7. 节假日提前2小时到机场
8. 高铁免取票，小孩需户口本
9. 忌冷热酸辣刺激饮食

**行李物品（40 项）**

1. 行李箱
2. 背包
3. 内衣裤
4. 袜子
5. 上衣
6. 外套
7. 裤子
8. 鞋子
9. 梳子
10. 剃须刀
11. 银行卡
12. 户口本，驾照，保单
13. 护肤品
14. 牙膏
15. 牙刷
16. 毛巾
17. 笔和纸
18. 嗒嗒球
19. 一次性毛巾袜裤垫等
20. 笔记本电脑
21. 笔记本电源，线
22. 笔记本耳机
23. 笔记本扩展坞
24. 笔记本鼠标
25. 工卡
26. 指甲剪
27. 防晒，驱蚊，药品
28. 眼罩，头枕
29. 雨伞
30. 水杯
31. 纸巾
32. 垃圾袋
33. 充电器，转换头，线
34. 充电宝
35. 身份证，护照，票
36. 手机，手表
37. 耳机
38. 眼镜
39. 钥匙
40. 零食

**离家关闭检查（30 项）**

1. 关燃气灶
2. 关煤气
3. 关窗户
4. 关换气扇
5. 关油烟机
6. 关空调
7. 关风扇
8. 关热水器
9. 关取暖器
10. 关加湿器
11. 关烘干机
12. 关饮水机
13. 关洗碗机
14. 关洗衣机
15. 关扫地机
16. 关打印机
17. 关厨房插座
18. 关卧室插座
19. 关洗手间插座
20. 拔掉充电器
21. 拔掉车充电器
22. 关电视
23. 关闹铃
24. 关灯
25. 关冰箱
26. 关电
27. 关水
28. 确认水电煤窗关闭
29. 清垃圾
30. 箱包零食钥匙关门

### 5.2 「极简生活清单」——50 项，6 类

`description`: `住 · 衣 · 食 · 行 · 工 · 玩`
映射规则：**类别 → 分组（group）**，**物品名称 → 项目名称（name）**，**推荐放的位置 → 项目备注（note）**。

| 类别 | 物品名称 | 推荐放的位置 |
|---|---|---|
| 住 | 床品 1 套 | 卧室衣柜 |
| 住 | 枕头被子 | 床铺 |
| 住 | 牙刷牙膏杯子毛巾 | 卫生间镜柜/挂钩 |
| 住 | 桶盆 | 卫生间 |
| 住 | 梳子电吹风 | 客厅抽屉 |
| 住 | 洗发沐浴二合一 | 淋浴区置物架 |
| 住 | 拖鞋 | 卫生间 |
| 住 | 卫生纸 | 卫生间储物柜 |
| 住 | 洗衣液 | 阳台洗衣区 |
| 住 | 扫把抹布 | 阳台清洁角 |
| 住 | 台灯 | 床头柜 |
| 住 | 充电器 | 床头插座旁 |
| 住 | 驱蚊液 | 卧室柜 |
| 住 | 剃须刀剪刀指甲剪 | 卫生间储物柜 |
| 住 | 垃圾桶垃圾袋 | 客厅抽屉 |
| 衣 | 基础上衣 2–3 件 | 衣柜挂衣区 |
| 衣 | 下装 2 条 | 衣柜挂衣区 |
| 衣 | 内衣袜子各 3 套 | 衣柜抽屉收纳盒 |
| 衣 | 外套 2 件 | 玄关衣帽钩/衣柜 |
| 衣 | 舒适鞋 2 双 | 玄关鞋柜 |
| 衣 | 睡衣 1 套 | 卧室衣柜 |
| 衣 | 围巾羽绒服 | 卧室衣柜 |
| 衣 | 衣架衣杆 | 卧室阳台 |
| 食 | 碗盘筷勺各 1 套 | 厨房沥水架 |
| 食 | 菜刀菜板 | 厨房 |
| 食 | 水杯 1 个 | 餐桌/随身包侧袋 |
| 食 | 小锅 1 个 | 灶台下柜 |
| 食 | 热水壶 1 个 | 厨房台面 |
| 食 | 米油菜 | 厨房 |
| 食 | 基础调味 2–3 瓶 | 灶台旁调味架 |
| 食 | 保鲜盒 2 个 | 厨房吊柜 |
| 食 | 围裙 | 厨房 |
| 食 | 洗洁精 | 厨房 |
| 行 | 双肩包 | 玄关挂钩 |
| 行 | 雨伞 | 玄关伞架 |
| 行 | 水壶 | 背包侧袋/玄关 |
| 行 | 身份证银行卡 | 随身证件袋 |
| 行 | 钥匙 | 玄关钥匙盘 |
| 行 | 手机手表 | 随身口袋/床头充电位 |
| 行 | 防晒霜驱蚊剂 | 玄关 |
| 行 | 眼镜 | 玄关 |
| 工 | 工牌 | 上班工牌背包内 |
| 工 | 笔记本电脑 | 2台个人和公司桌子上 |
| 工 | 笔记本适配器和线 | 100w多出口适配桌子上 |
| 工 | 无线鼠标 | 个人和公司桌子上 |
| 工 | 笔记本耳机 | 会议耳机桌子上 |
| 工 | 笔记本扩展坞 | 扩展接口桌子上 |
| 工 | 网络路由器 | 客厅网络盒 |
| 玩 | 嗒嗒球或板羽球 | 客厅 |
| 玩 | 毽子 | 客厅 |

分组计数：住 15、衣 8、食 10、行 8、工 7、玩 2。

---

## 6. UI / 视觉规范

| 项目 | 规格 |
|---|---|
| 主题 | `useMaterial3: true`，`ColorScheme.fromSeed(seedColor: #2563EB, brightness: light)` |
| AppBar | 居中标题、`elevation: 0`、`scrolledUnderElevation: 1` |
| 卡片 | `CardTheme(elevation: 0, borderRadius: 16)` |
| 输入框 | `filled: true`，圆角 12，无默认边框；聚焦时 `#2563EB` 1.5px 边框 |
| 按钮 | `ElevatedButton` 圆角 12，`padding: 20×12` |
| 完成态颜色 | 绿色 `#059669`（文字/图标）、`#10B981`（进度条/图标底色 14% 透明） |
| 主色 | `#2563EB` |
| 列表内边距 | 页面左右 12/16，底部 100（避免被悬浮按钮遮挡） |
| 备注显示 | 最多 2 行，2px 间距，12px 字体，次要文字色 |

应用图标：蓝色渐变圆角方底 + 白色清单卡片 + 两行绿色对勾 + 一行未勾线条；提供 mdpi 48 / hdpi 72 / xhdpi 96 / xxhdpi 144 / xxxhdpi 192 五套 PNG。

---

## 7. 关键实现约束与避坑记录

1. **Flutter 3.0 的 `ReorderableListView` 冲突**：页面级只能有**一个** `ReorderableListView` 实例，且必须用 `ValueKey(item.id)`；若为每个分组各建一个排序列表，多个实例会共享内部 `GlobalKey` 导致渲染异常。因此采用「整页单一排序列表 + 行模型 `_Row`（header/item）」方案，在 `onReorder` 中把全局索引换算成组内索引。
2. **ID 唯一性**：默认清单批量创建 79 / 50 项时必须用时间戳 + 自增序号，否则同微秒内 ID 重复触发 `Duplicate GlobalKey`。
3. **删除弹窗控制器生命周期**：`TextEditingController` 必须放在 `StatefulWidget` 的 State 中并在 `dispose` 释放；不可在 `showDialog` 返回后才 dispose，否则关闭动画期间报错。
4. **筛选/搜索时禁用排序**：`_isFiltering = _query.isNotEmpty || _filter != 0` 为真时，切普通 `ListView.builder`、隐藏拖动把手与上下箭头、分组折叠失效，防止索引与全量数据错位。
5. **全局构建环境**（若需在本沙箱复现）：Java 11（`/root/.sdkman/candidates/java/11.0.26-zulu`）、Android SDK 33 + build-tools 33.0.2（`/opt/android-sdk`）、Gradle 7.4（`distributionUrl` 指向 `https://mirrors.cloud.tencent.com/gradle/gradle-7.4-all.zip`）、`~/.gradle/init.gradle` 配置国内镜像仓库。Gradle 官方发行包直链可能出现 SSL 中断，务必走镜像。
6. **Flutter 3.0 API 差异**：使用 `ElevatedButton.styleFrom(primary: ...)` 而非 `backgroundColor`；`Colors` 透明度用 `.withOpacity()`；图标 `Icons.playlist_check` 在该版本不存在，改用 `Icons.format_list_numbered`。

---

## 8. 测试与验收标准

重建后应至少覆盖以下 13 项自动化测试（`flutter test` 与 `flutter analyze` 均须全绿）：

**数据层（`widget_test.dart`）**
1. 出门清单 79 项、三组 9/40/30、ID 无重复、首末项正确
2. 勾选 / 组内重排 / 重置行为
3. 极简生活清单 50 项、六类 15/8/10/8/7/2、位置写入备注、ID 无重复
4. `upgradeMinimalLifeChecklist` 补齐新增项、保留勾选、处理改名映射并保留自定义项

**UI 流程层（`app_flow_test.dart`，mock MethodChannel 到临时目录）**
5. 首页展示两张默认清单及分组进度
6. 勾选项目 → 重置全部（含确认弹窗）
7. 全局搜索项目（可直接勾选）
8. 创建新清单
9. 删除项目需输入完整名称确认（输入错误不可删）
10. 删除清单需输入完整名称确认
11. 极简生活清单展示类别与位置备注
12. v1 旧数据升级补加极简生活清单并保留勾选
13. v2 数据升级为 50 项并保留勾选、不重复升级

**打包校验**：`flutter build apk --release` 成功；`apksigner verify` 通过；`aapt2 dump badging` 中包名为 `com.leon.checklist_app`、应用名为「清单助手」。

---

## 9. 从零重建步骤

```bash
# 1. 生成 Flutter Android 工程
flutter create --platforms=android --org com.leon --project-name checklist_app /workspace/checklist_app

# 2. 按第 2.2 节创建 lib/ 下 5 个 Dart 文件，按第 3~6 节实现

# 3. 修改 Android 配置
#    - AndroidManifest.xml: android:label="清单助手"
#    - build.gradle: compileSdkVersion 33 / targetSdkVersion 33 / applicationId "com.leon.checklist_app"
#    - MainActivity.kt: MethodChannel("com.leon.checklist_app/storage") 返回 filesDir.absolutePath
#    - gradle-wrapper.properties: distributionUrl 指向腾讯云 Gradle 7.4 镜像
#    - 替换 mipmap-*/ic_launcher.png 为清单图标

# 4. 分析与测试
flutter analyze && flutter test

# 5. 编译与签名校验
flutter build apk --release
/opt/android-sdk/build-tools/33.0.2/apksigner verify build/app/outputs/flutter-apk/app-release.apk
```

---

## 10. 后续可扩展方向（当前未实现）

- 备份 / 导出 / 导入 JSON（便于换机）
- 定时提醒、通知
- 自定义分组模板与清单模板库
- 正式签名配置（上架应用商店前必须替换 debug 签名）
- 深色主题、清单内批量勾选、项目完成时间记录