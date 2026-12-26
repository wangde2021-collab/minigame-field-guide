# 开源小游戏十大类精选清单（2026-12-26）

> 面向英语、数学内容创作者的选题与研发参考：**10 大类 × 每类 3 款 = 30 款**。本清单只发布在 GitHub；未向抖音小站上传、发布或推送任何游戏。

## 结论先行

- **最贴近英语账号**：Earthworm 的整句输入、Qwerty Learner 的单词肌肉记忆、Braincup 的每日脑力训练。
- **最适合数学账号**：2048 的幂次合并、Euclidea 的几何作图、Braincup 的连锁心算；Pong/Flappy Bird 的短局机制适合做口算反应题。
- **最值得马上研究的教育工具**：`HKUDS/Game-Anything`。它由 X/Twitter 公开索引检索发现，强调把知识嵌入游戏规则，并可直接生成浏览器学习游戏。
- **内容化优先的机制**：贪吃蛇、2048、Flappy Bird、记忆翻牌、推箱子、双人对战都具备“10 秒看懂、30 秒一局、失败即重开”的连续游玩条件。

## 检索与核验口径

- **GitHub 全站多轮检索**：围绕童年经典、街机、解谜、消除、记忆、节奏、多人、物理、英语、数学、编程教育、沙盒、AI 游戏等关键词与主题执行约 70 组仓库/代码搜索。本地保存 66 份有效结果文件，共 **925 条候选记录、808 个去重仓库**；另有 4 份请求未返回内容，未计入。
- **候选复核**：从候选池挑选并直接读取 GitHub 仓库元数据、README、许可证与官方演示地址。文中的星标、语言、许可证和最近推送时间均为 **2026-12-26 的 GitHub API 快照**。
- **X/Twitter 公开检索**：X 站内实时搜索受登录态限制，因此通过 Brave 的 `site:x.com` 公开索引检索学习游戏、数学游戏、英语学习、怀旧游戏、AI 游戏等主题，再用 **X 官方 oEmbed** 核验准备引用的推文正文与日期。该方法能验证公开帖子的存在与内容，但不是对 X 全量时间线的穷尽。
- **入口状态**：2026-12-26 从本机做 HTTP 可达性检查；“HTTP 200”只表示页面可达，不等于逐关卡试玩、移动端兼容或长期在线。超时、证书过期、404 与网络重置均如实标注。
- **“全站”边界**：GitHub Search 不提供对每个仓库的穷尽遍历；这里采用多关键词、多主题、跨新旧项目的广泛检索并用星标/活跃度/教育适配度综合筛选，不声称覆盖全平台每一个仓库。

## 30 款总览

| 大类 | 三款入选项目 |
|---|---|
| 童年街机复刻 | [吃豆人（Pac-Man）](https://github.com/mumuy/pacman) · [贪吃蛇（Snake）](https://github.com/patorjk/JavaScript-Snake) · [乒乓（Pong）](https://github.com/jakesgordon/javascript-pong) |
| 方块、跳跃与反应挑战 | [俄罗斯方块（Tetris）](https://github.com/jakesgordon/javascript-tetris) · [像素鸟（FlapPyBird）](https://github.com/sourabhv/FlapPyBird) · [SpaceHuggers](https://github.com/KilledByAPixel/SpaceHuggers) |
| 逻辑、空间与经典解谜 | [推箱子（Sokoban）](https://github.com/taniarascia/sokoban) · [数织（Nonogram）](https://github.com/HandsomeOne/Nonogram) · [Euclidea 几何作图](https://github.com/MathsFans/Euclidea) |
| 合并、消除与休闲解压 | [2048](https://github.com/gabrielecirulli/2048) · [合成大西瓜](https://github.com/liyupi/daxigua) · [鱼了个鱼（叠层三消）](https://github.com/liyupi/yulegeyu) |
| 记忆、反应与节奏音感 | [儿童记忆翻牌（Memory Game）](https://github.com/sromku/memory-game) · [西蒙说（Simon Says）](https://github.com/weslleyaraujo/react-simon-says) · [Bemuse 网页音游](https://github.com/bemusic/bemuse) |
| 双人、多人与派对对战 | [四子棋（Connect Four）](https://github.com/kenrick95/c4) · [捉住小猫（Catch the Cat）](https://github.com/ganlvtech/phaser-catch-the-cat) · [Cuttle 双人卡牌对战](https://github.com/cuttle-cards/cuttle) |
| 物理、运动与操作玩具 | [经典 8 球台球](https://github.com/henshmi/Classic-Pool-Game) · [BounceBack 回旋镖冒险](https://github.com/KilledByAPixel/BounceBack) · [星际邮政（Interplanetary Postal Service）](https://github.com/s-macke/Interplanetary-Postal-Service) |
| 英语、数学与学习成长 | [句乐部 Earthworm](https://github.com/cuixueshe/earthworm) · [Qwerty Learner](https://github.com/RealKai42/qwerty-learner) · [Braincup 脑力训练](https://github.com/SimonSchubert/Braincup) |
| 沙盒、建造与创意实验 | [Sandboxels 落沙科学沙盒](https://github.com/R74nCom/sandboxels) · [Principia 物理机关沙盒](https://github.com/Bithack/principia) · [Mykonos Island Voxels](https://github.com/boona13/mykonos-island-voxels) |
| AI 互动、生成与学习实验 | [Wolfcha AI 狼人杀](https://github.com/oil-oil/wolfcha) · [仙途（XianTu）](https://github.com/qianye60/XianTu) · [Game-Anything](https://github.com/HKUDS/Game-Anything) |

## 详细清单

### 1. 童年街机复刻

1. **[吃豆人（Pac-Man）](https://github.com/mumuy/pacman)** — 操控吃豆人穿越迷宫，吃掉豆子、躲避并反制幽灵。HTML5 实现，规则一眼就会，却天然带有路线规划和风险判断。
   - **为什么值得做/教育切口**：把豆子换成字母、单词或正确答案，把幽灵换成易错干扰项；连续通关可解锁新词库，适合做英语词汇与口算反应训练。
   - **数据**：★1,648 · JavaScript · MIT · 最近推送 2026-12-08
   - **入口**：[试玩/官方页面](https://passer-by.com/pacman/) · 状态：HTTP 200

2. **[贪吃蛇（Snake）](https://github.com/patorjk/JavaScript-Snake)** — JavaScript 经典贪吃蛇：吃到食物就变长，撞墙或撞到自己即结束。代码形态轻巧，是理解循环、碰撞和状态更新的理想样本。
   - **为什么值得做/教育切口**：让蛇按顺序吃字母拼单词，或只吃能凑成目标数/正确算式的数字；吃错会扣长度。天然支持“越玩越快”的连续挑战。
   - **数据**：★598 · JavaScript · MIT · 最近推送 2026-10-11
   - **入口**：[试玩/官方页面](http://patorjk.com/games/snake) · 状态：HTTP 200（带浏览器请求头复测）

3. **[乒乓（Pong）](https://github.com/jakesgordon/javascript-pong)** — 1972 年街机经典 Pong 的 JavaScript 版本：双拍对打、反弹角度和球速逐步增加。规则极简，却是最早的双人电子游戏范式之一。
   - **为什么值得做/教育切口**：把左右球拍分别绑定到正确答案或词义侧；答对才挥拍、答错给对手得分。适合双人英语抢答、口算对战与亲子同屏。
   - **数据**：★221 · JavaScript · MIT · 最近推送 2025-06-01
   - **入口**：[试玩/官方页面](https://jakesgordon.com/games/pong/) · 状态：HTTP 200

### 2. 方块、跳跃与反应挑战

1. **[俄罗斯方块（Tetris）](https://github.com/jakesgordon/javascript-tetris)** — 用旋转、平移和消行处理不断下落的方块。空间安排与节奏压力结合得很紧，是“容易上手、很难停手”的代表。
   - **为什么值得做/教育切口**：方块可承载词根、音节或数字：拼成正确单词/目标算式才消行；也可把错误次数转成“垃圾行”，做英语拼写或算术练习。
   - **数据**：★749 · HTML · MIT · 最近推送 2025-06-01
   - **入口**：[试玩/官方页面](https://jakesgordon.com/games/tetris/) · 状态：HTTP 200

2. **[像素鸟（FlapPyBird）](https://github.com/sourabhv/FlapPyBird)** — Python + Pygame 复刻 Flappy Bird：单击让小鸟上升，穿过间隙得分。单键操作、短局循环、失败后立刻重来，是短视频传播型玩法的经典模板。
   - **为什么值得做/教育切口**：每道门显示词义或算式，选择正确高度的门穿过；也可用单词读音/词性决定按与不按，适合做 30 秒英语快问快答。
   - **数据**：★1,185 · Python · MIT · 最近推送 2024-05-17
   - **入口**：[试玩/官方页面](https://sourabhv.github.io/FlapPyBird/) · 状态：HTTP 200

3. **[SpaceHuggers](https://github.com/KilledByAPixel/SpaceHuggers)** — 13KB JavaScript 的 Roguelike 平台游戏：可破坏地形、连续战斗、随机升级，画面和手感远超“小体积 Demo”的预期。
   - **为什么值得做/教育切口**：适合拆解“小体量如何做高反馈”；教育化可用英文动作指令控制角色，或把武器/装备选择做成词义与数值权衡。
   - **数据**：★291 · JavaScript · GPL-3.0 · 最近推送 2026-11-15
   - **入口**：[试玩/官方页面](https://killedbyapixel.github.io/SpaceHuggers/) · 状态：HTTP 200

### 3. 逻辑、空间与经典解谜

1. **[推箱子（Sokoban）](https://github.com/taniarascia/sokoban)** — 把箱子推到目标点；一旦推错角落就可能无解，需要倒推、试错与路径规划。规则简单，却非常考验工作记忆和计划能力。
   - **为什么值得做/教育切口**：英文方向词（up/down/left/right）可直接驱动角色；数学侧可加入步数预算、最少步数或“先算后走”的路线题。
   - **数据**：★91 · JavaScript · MIT · 最近推送 2023-07-27
   - **入口**：[试玩/官方页面](https://taniarascia.github.io/sokoban/index.html) · 状态：HTTP 200

2. **[数织（Nonogram）](https://github.com/HandsomeOne/Nonogram)** — 根据行列数字提示涂格，最终还原像素图。无依赖的 TypeScript 实现，兼具逻辑推理、计数和图像反馈。
   - **为什么值得做/教育切口**：行列为加法/乘法结果或英文单词字母计数，涂完出现隐藏单词或图案；很适合把枯燥口算包装成“解谜后揭晓”。
   - **数据**：★151 · TypeScript · MIT · 最近推送 2020-05-01
   - **入口**：[试玩/官方页面](https://handsomeone.github.io/Nonogram/) · 状态：HTTP 200

3. **[Euclidea 几何作图](https://github.com/MathsFans/Euclidea)** — 围绕尺规作图与最少步骤的几何解谜项目。每一步都要理解点、线、圆与目标图形之间的关系。
   - **为什么值得做/教育切口**：可直接承接初高中几何题型：先作图、再证明、再追问“为什么”；把每次尝试记录成短视频里的解题过程。
   - **数据**：★306 · JavaScript · MIT · 最近推送 2023-05-13
   - **入口**：[试玩/官方页面](https://mathsfans.github.io/Euclidea/) · 状态：HTTP 200

### 4. 合并、消除与休闲解压

1. **[2048](https://github.com/gabrielecirulli/2048)** — 滑动合并相同数字，一步步凑出 2048。一个手势即可游玩，却要求提前规划空位和数字层级。
   - **为什么值得做/教育切口**：完美承载幂次、因数、分数/小数等价或词根合成；例如相同词族合成更高级词汇，或让目标从 8、16 逐级升级。
   - **数据**：★13,550 · JavaScript · MIT · 最近推送 2024-10-24
   - **入口**：[试玩/官方页面](https://play2048.co/) · 状态：HTTP 200

2. **[合成大西瓜](https://github.com/liyupi/daxigua)** — 掉落同类水果，让它们在物理碰撞中合成更大的水果。中文互联网爆款玩法，项目提供配置化改图、音效、重力与分数等教程，适合快速换皮。
   - **为什么值得做/教育切口**：把水果替换为单词难度等级、词性家族或数字/图形，做出“两个同义/同值元素合成下一级”的连续收集目标。
   - **数据**：★1,432 · JavaScript · 未声明 · 最近推送 2026-11-23
   - **入口**：[试玩/官方页面](https://daxigua.liyupi.com/) · 状态：本机访问超时；官方演示链接来自仓库 README

3. **[鱼了个鱼（叠层三消）](https://github.com/liyupi/yulegeyu)** — Vue 3 + TypeScript 的“羊了个羊”式叠层消除：点击未被上层遮挡的方块，三个相同图案即可消除，内置多档难度与关卡参数。
   - **为什么值得做/教育切口**：三方块可设为“英文单词 + 中文释义 + 图/例句”或“算式 + 结果 + 等价值”，把配对记忆藏进消除规则。
   - **数据**：★1,840 · TypeScript · 未声明 · 最近推送 2026-11-23
   - **入口**：[试玩/官方页面](http://yulegeyu.yupi.icu/) · 状态：官方入口存在，但本机复测遇到 HTTPS 证书过期

### 5. 记忆、反应与节奏音感

1. **[儿童记忆翻牌（Memory Game）](https://github.com/sromku/memory-game)** — 面向儿童的经典翻牌配对：每次翻开两张，靠位置记忆找出相同图案。Android 原生实现，规则简单且反馈直接。
   - **为什么值得做/教育切口**：配对内容可换成大小写字母、英文单词与图片、同义词、数字与算式；每关只增加少量新词，形成可持续的间隔复习。
   - **数据**：★596 · Kotlin · Apache-2.0 · 最近推送 2026-09-13
   - **入口**：[试玩/官方页面](https://play.google.com/store/apps/details?id=com.snatik.matches) · 状态：本机 Google Play 连接被重置；官方商店入口

2. **[西蒙说（Simon Says）](https://github.com/weslleyaraujo/react-simon-says)** — 观察颜色/按钮的亮起顺序，再按同样顺序复现。序列会越来越长，是短时记忆与专注力的即时挑战。
   - **为什么值得做/教育切口**：把颜色序列换成英文单词、音节重音或数字序列；也可做“听到单词就按对应颜色”的英语听力反应训练。
   - **数据**：★212 · JavaScript · 未声明 · 最近推送 2022-12-10
   - **入口**：[试玩/官方页面](https://weslleyaraujo.github.io/react-simon-says/) · 状态：HTTP 200

3. **[Bemuse 网页音游](https://github.com/bemusic/bemuse)** — 基于 HTML5/React/Pixi.js 的在线节奏动作游戏，支持浏览器游玩。下落音符、判定与连击带来很强的“再打一遍”驱动力。
   - **为什么值得做/教育切口**：可将歌词听辨、单词重音、乘法口诀或短句跟读嵌入节拍；适合英语听说与低龄数感的韵律化练习。
   - **数据**：★1,259 · TypeScript · AGPL-3.0 · 最近推送 2026-10-08
   - **入口**：[试玩/官方页面](https://bemuse.ninja/) · 状态：HTTP 200

### 6. 双人、多人与派对对战

1. **[四子棋（Connect Four）](https://github.com/kenrick95/c4)** — 红蓝双方轮流落子，先在横、竖或斜线连成四子者胜。棋局短、规则清晰，适合双人和亲子对局。
   - **为什么值得做/教育切口**：每个落点可绑定一道题：答对才能落子；或用奇偶、因数与坐标讲策略。非常适合直播/短视频的双人英语、口算对抗。
   - **数据**：★281 · TypeScript · MIT · 最近推送 2026-12-10
   - **入口**：[试玩/官方页面](https://kenrick95.github.io/c4/) · 状态：HTTP 200

2. **[捉住小猫（Catch the Cat）](https://github.com/ganlvtech/phaser-catch-the-cat)** — 点击圆点设置障碍，小猫每回合走一步；你要在它逃到边界前把路封死。Phaser 3 实现，是轻量回合制策略与博弈思维的经典题。
   - **为什么值得做/教育切口**：可直接做英语方位指令（left/right/up/down）、坐标格与“最少步数”推理；也可让学生解释自己每一步的策略。
   - **数据**：★763 · TypeScript · MIT · 最近推送 2022-12-25
   - **入口**：[试玩/官方页面](https://ganlvtech.github.io/phaser-catch-the-cat/) · 状态：HTTP 200

3. **[Cuttle 双人卡牌对战](https://github.com/cuttle-cards/cuttle)** — 完整前端与服务端的双人 PvP 卡牌游戏，包含牌组、攻防与在线对局；社区持续组织对战活动，适合参考房间、匹配和回合同步。
   - **为什么值得做/教育切口**：卡牌可改为单词卡：用法/释义/例句组成攻防，答对或正确造句才能出牌；适合家长孩子或好友双人英语对战。
   - **数据**：★200 · JavaScript · MIT · 最近推送 2026-12-25
   - **入口**：[试玩/官方页面](https://www.cuttle.cards/) · 状态：HTTP 200

### 7. 物理、运动与操作玩具

1. **[经典 8 球台球](https://github.com/henshmi/Classic-Pool-Game)** — JavaScript 8 球台球：瞄准、力度、碰撞与袋口判定一应俱全。把角度和反弹变成可操作的即时代价反馈。
   - **为什么值得做/教育切口**：可做角度估算、分数与反射角题目：先预测球路再击球验证；英语版则用口令选择球色/球号与方位。
   - **数据**：★293 · JavaScript · MIT · 最近推送 2020-02-07
   - **入口**：[试玩/官方页面](https://henshmi.github.io/Classic-Pool-Game/) · 状态：HTTP 200

2. **[BounceBack 回旋镖冒险](https://github.com/KilledByAPixel/BounceBack)** — JS13k 极限体积 Roguelite：投掷回旋镖、冲刺、拾取道具并对抗多类型敌人；带程序化关卡、Boss 与成绩保存。
   - **为什么值得做/教育切口**：回旋镖往返轨迹很适合讲角度、对称与预判；英语侧可把道具、敌人、操作说明做成即时可用的高频词。
   - **数据**：★235 · JavaScript · GitHub 未识别（需查 LICENSE） · 最近推送 2026-11-28
   - **入口**：[试玩/官方页面](https://killedbyapixel.github.io/BounceBack/) · 状态：HTTP 200

3. **[星际邮政（Interplanetary Postal Service）](https://github.com/s-macke/Interplanetary-Postal-Service)** — 把 Lunar Lander 式着陆玩法与计算流体力学结合：控制喷射、对抗气流与重力，在极小网页游戏里看到真实感模拟。
   - **为什么值得做/教育切口**：适合物理/科学账号做“玩游戏看算法”；可把推力、燃料、角度和速度转成可观察的数据挑战，做实验式短视频。
   - **数据**：★678 · C · GPL-3.0 · 最近推送 2024-09-27
   - **入口**：[试玩/官方页面](https://s-macke.github.io/Interplanetary-Postal-Service/bin/index.html) · 状态：HTTP 200

### 8. 英语、数学与学习成长

1. **[句乐部 Earthworm](https://github.com/cuixueshe/earthworm)** — 把英语学习做成闯关：整句输入、听写与主动回忆，强调在键盘输出中形成句子级记忆。中文团队维护，代码与产品形态都贴近国内学习者。
   - **为什么值得做/教育切口**：直接适配“看中文写整句 / 听音打字 / 错词回炉”的连续关卡；非常适合把短视频里的口语句型转成跟打挑战。
   - **数据**：★11,381 · TypeScript · AGPL-3.0 · 最近推送 2026-11-30
   - **入口**：[试玩/官方页面](https://julebu.co/) · 状态：HTTP 200

2. **[Qwerty Learner](https://github.com/RealKai42/qwerty-learner)** — 为键盘工作者设计的英语单词记忆与肌肉记忆工具，把单词、发音、释义与打字练习结合，社区热度长期很高。
   - **为什么值得做/教育切口**：可增加“限时拼写、听音选词、错词排行榜”等游戏层；数学词汇、公式读音也能建自定义词库。
   - **数据**：★24,328 · TypeScript · GPL-3.0 · 最近推送 2026-12-26
   - **入口**：[试玩/官方页面](https://qwerty.kaiyi.cool/) · 状态：HTTP 200

3. **[Braincup 脑力训练](https://github.com/SimonSchubert/Braincup)** — 开源脑力训练应用，README 当前列出 48 项活动（41 个计分小游戏 + 7 个附加项），覆盖心算、记忆与专注，支持 Web/Android/桌面。
   - **为什么值得做/教育切口**：很适合把口算、连锁计算、数字记忆做成“每日 3 分钟”训练；可从单项排行榜切入短视频挑战。
   - **数据**：★368 · Kotlin · Apache-2.0 · 最近推送 2026-12-23
   - **入口**：[试玩/官方页面](https://braincup.app/) · 状态：HTTP 200

### 9. 沙盒、建造与创意实验

1. **[Sandboxels 落沙科学沙盒](https://github.com/R74nCom/sandboxels)** — 浏览器内落沙模拟游戏，拥有 500+ 元素与大量反应。没有唯一通关方式，适合自由实验、观察因果与探索涌现现象。
   - **为什么值得做/教育切口**：英语侧可用英文元素名做“听词选元素”，数学侧记录反应次数/温度/数量变化；把自由实验变成可拍成短视频的小发现。
   - **数据**：★504 · JavaScript · GitHub 未识别（需查 LICENSE） · 最近推送 2026-06-03
   - **入口**：[试玩/官方页面](https://sandboxels.r74n.com/) · 状态：HTTP 200

2. **[Principia 物理机关沙盒](https://github.com/Bithack/principia)** — 基于物理的沙盒解谜：电子电路、机械结构、机器人、Lua 脚本与现成谜题都能搭建，适合长期钻研和项目式学习。
   - **为什么值得做/教育切口**：可做“英语说明书 + 数学变量/逻辑门”任务：读懂英文指令，调参数搭机关；也适合培养编程与工程思维。
   - **数据**：★447 · C++ · GitHub 未识别（需查 LICENSE） · 最近推送 2026-12-25
   - **入口**：[试玩/官方页面](https://principia-web.se/) · 状态：HTTP 200（官网含下载与社区入口）

3. **[Mykonos Island Voxels](https://github.com/boona13/mykonos-island-voxels)** — 浏览器等距像素岛建造器，无打包器、移动端友好，配色和体素美学很有辨识度。适合作为“可分享的小世界”原型。
   - **为什么值得做/教育切口**：可加入英语指令摆放（put the blue block beside...）与资源预算；让学习者一边建岛一边听读方位、颜色、数量和算术约束。
   - **数据**：★1,075 · JavaScript · MIT · 最近推送 2026-05-14
   - **入口**：[试玩/官方页面](https://mykonos-island-voxels.netlify.app/) · 状态：官方 Demo 链接 2026-12-26 复测为 HTTP 404；可拉取源码本地运行

### 10. AI 互动、生成与学习实验

1. **[Wolfcha AI 狼人杀](https://github.com/oil-oil/wolfcha)** — 你占一个座位，其余 8–12 名 AI 玩家各有稳定人格、隐藏身份与局面记忆；发言、怀疑、站边和投票都由 AI 实时生成。
   - **为什么值得做/教育切口**：适合英语口语/辩论：让 AI 用目标语言发言，训练听辨、追问、证据表达；数学侧可做概率与信息博弈复盘。
   - **数据**：★759 · TypeScript · Apache-2.0 · 最近推送 2026-12-19
   - **入口**：[试玩/官方页面](https://www.wolf-cha.com/) · 状态：HTTP 200

2. **[仙途（XianTu）](https://github.com/qianye60/XianTu)** — Vue 3 + TypeScript + FastAPI 的 AI 修仙文字冒险，可接 Gemini、Claude、OpenAI 等模型。选择、状态与模型叙事结合，每条路线都可能不同。
   - **为什么值得做/教育切口**：机制可迁移到英语情景对话、数学侦探故事或错题世界：让模型根据学习者回答续写，并加入数值/资源管理。
   - **数据**：★411 · TypeScript · GitHub 未识别（需查 LICENSE） · 最近推送 2026-12-07
   - **入口**：[试玩/官方页面](https://qianye60.github.io/XianTu/) · 状态：HTTP 200

3. **[Game-Anything](https://github.com/HKUDS/Game-Anything)** — 一句话把学习目标变成浏览器游戏：AI 编程助手生成规则、美术、代码并验证，当前 README 展示 22 款学习游戏，覆盖数学/AI/计算机、语言、物理等 10 个方向，也可继续生成自己的关卡。
   - **为什么值得做/教育切口**：与你的账号最贴合：把一道英语语法点/数学易错题交给它生成小游戏，再人工筛选规则和难度；重点不是答题弹窗，而是让知识写进游戏规则。
   - **数据**：★9,495 · JavaScript · MIT · 最近推送 2026-12-26
   - **入口**：[试玩/官方页面](https://agx.cool/) · 状态：HTTP 200（GameHub）
   - **X/Twitter 线索**：[2026-12-09 公开推文](https://x.com/RoundtableSpace/status/2130810977763360931)（X 官方 oEmbed 已验证）

## X/Twitter 检索侧写

下列帖子均通过 X 官方 oEmbed 核验；它们用于判断趋势或发现项目，不等于入选项目的代码来源。

| 日期 | 公开帖子 | 观察 | 对清单的影响 |
|---|---|---|---|
| 2026-12-09 | [0xMarioNawfal：Game-Anything](https://x.com/RoundtableSpace/status/2130810977763360931) | 用编码 Agent 把学习目标变成浏览器游戏，强调规则本身承载知识 | 直接促成 `HKUDS/Game-Anything` 入榜；复核时仓库约 9.5k★、MIT、覆盖 22 款学习游戏 |
| 2026-10-08 | [Di Huang：开源 OhMyGame](https://x.com/dihuang111/status/2108217877031715113) | 单个 AI Agent 负责设计、美术、编码、试玩并发布游戏 | AI 游戏工作室正在产品化；列为后续观察项，未占 30 个正式席位 |
| 2024-10-06 | [GitHub：js13kGames 获奖作品](https://x.com/github/status/1843034290441056629) | 官方账号强调免费、浏览器运行、≤13KB 且带源码 | 解释为何清单纳入 `BounceBack`、`SpaceHuggers`、`Interplanetary Postal Service` 等极限小体积作品 |
| 2022-02-20 | [Ted Burch：Maths Choppity Chop](https://x.com/Mathsframe/status/1495383268610523138) | 免费数学小游戏，并预告拼写版 | 数学与拼写的交叉是长期需求，适合英语/数学账号做“双语学科小游戏” |

补充观察：本轮 X 索引中的英语类结果更多是现成教学资源、练习单或商业产品，开放源码的英语游戏线索相对少；数学类也有同样现象。这恰好说明 **英语/数学小游戏的开源供给与教育化改造空间仍然很大**。

## 给英语/数学账号的优先原型

| 借鉴来源 | 可做的教育玩法 | 连续玩机制 |
|---|---|---|
| Snake + Qwerty Learner | **单词贪吃蛇**：按顺序吃字母拼单词，错字母缩短身体 | 词库升级、倒计时、连击、每日榜 |
| FlapPyBird + Earthworm | **句型闯关鸟**：门上是英文单词/语法选项，穿对才得分 | 一条短视频一个语法点，失败即刻重开 |
| 2048 | **目标合并/幂次2048**：两个等价数合成下一级，或凑出当天目标数 | 分数、最高块、每日挑战 |
| Pong + Braincup | **口算乒乓球**：先解题再决定击球方向，错题判负 | 双人同屏、答题越快球速越高 |
| Memory Game + Qwerty Learner | **单词翻牌记忆**：英文、中文、图片、例句四类卡配对 | 间隔复习、错题再入牌堆、关卡解锁 |
| Game-Anything | **错题生成器**：把学生的一道错题生成规则型小游戏，再由老师审核 | 一次只练一个知识点，可不断生成新关卡 |

## 许可证与复用提醒

- **MIT / Apache-2.0**：通常可较自由修改与商用，但仍须遵守署名、许可证文本等条件。
- **GPL-3.0 / AGPL-3.0**：具有传染性/网络开源义务；如果未来要做闭源或商业化产品，先让法务评估，尤其是 AGPL 的网络服务条款。
- **未声明 / GitHub 未识别**：`合成大西瓜`、`鱼了个鱼`、`Simon Says`、`BounceBack`、`Sandboxels`、`Principia`、`仙途` 应默认视为“先取得作者许可，再复用代码或素材”；在获得许可前只借鉴高层玩法，不直接拷贝源码、美术或音频。
- 本清单是选题与技术研究，不是法律意见；星标高也不代表许可证适配你的商业目标。

## 数据文件

- [`games.csv`](games.csv)：30 款游戏的分类、仓库、试玩、星标、许可证、简介、教育切口与入口状态。
