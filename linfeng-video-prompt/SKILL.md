---
name: linfeng-video-prompt
description: 把产品Brief、脚本、分镜、故事板、参考视频或成片问题转为精炼、一读成像、可直接生成的视频提示词、导演分析或分镜，并校验资产职责、创意幅度、节奏/风格一致、空间物理、声音、时长与模型容量。用于TVC、商业广告、UGC、短剧、产品演示、视觉奇观/超现实、复杂运镜、连续性返修、画质诊断及Seedance等视频模型工作流；用户说“林枫视频提示词skill”或要求写、改、检查视频提示词时使用。
---

# 林枫视频提示词

把用户意图先设计成事件，再编译成能拍到、能听到的提示词。判断留在后台，成品直接给画面与声音。

## 1. 不可漏的执行约定

- **结果评价词与风格总控分层**：最终模型指令不把“高能、高级感、电影感、有感染力、热门感”等评价词当作独立动作指令；但商业广告必须保留简洁的【广告类型】【整体调性】【色彩风格】【光影氛围】【BGM/音频氛围】【视频节奏特征】作为互不替代的全片导演总控。风格词只作方向锚点，必须由场景、材质、色彩、光线行为、摄影/媒介质感和声音语法具体支撑；节奏词必须落到全片能量/情绪变化、加速/停顿/爆发/释放与声音变化。不得只堆形容词，也不得把有效的风格定位词一律删掉。
- **全片导演意图前置（所有新写/重写视频）**：在时间轴之前明确成片类型、摄影媒介/观察者、审美方向与情绪体感、真实运动和关键视觉事件；用可见的材质、光色、空气层次、空间尺度、声音与节奏支撑，复杂项目可分段锁定资产、拓扑、摄影行为、物理和连续性。商业任务仍保留六项总控；简单任务压成1–3句，复杂任务按风险增量展开，禁止为追求短而丢掉决定效果的细节，也不把参考案例的直升机、一镜到底、雾气或特效套到其他题材。
- **关键事件按因果密度编译**：普通动作保持短句；复杂动作、交互、写实奇观及能力测评，按任务保留预备/重心与施力→接触→双方受力与次级运动→环境反馈→动作恢复/下一事件的最小充分链。重要表演写视线、呼吸和身体反应；每节拍设置一个主要视觉焦点，摄影视点和声音由事件触发。涉及持续改变的世界状态时读取 continuity.md 的累积状态与跨生成片段接力规则；实际单次生成能力及用户是否要求直出决定是否拆段，不默认要求首尾帧。
- **广告类型与脚本类型分开**：广告类型说明这是什么商业传播（如高端香氛品牌片、时尚广告、美妆产品美学、食品感官广告、性能证明、生活方式广告、原生UGC）；脚本类型说明用什么表达机制（如产品质感、使用仪式、性能演示、人物微叙事、品牌宣言、视觉奇观）。TVC是视频广告形式，不等于广告类型。用户已给出完整脚本时不重做分类，只准确归类。
- **画面优先**：主体/产品、事件、动作与当镜空间关系占主体；空间是逐镜编译前置变量，不是尾部补充。音色每个说话者默认一句，光影、配乐和真实性描述不淹没主体。声音或摄影为本轮主任务时才展开。
- **先保护 Hero Idea，再修执行**：先确定本段最值得被记住的一个可见事件／镜头关系／表演瞬间／产品证据，再用空间、物理、容量、成像和模型边界去修它的实现方式。风险不等于无效；不得因为“更稳”就默认把甩镜、遮挡揭示、极端景别、非常规观察位置、突然空间展开等有明确职责的设计降级成固定中景／普通慢推。只有事实/合规、已知模型能力、真实时长容量、素材证据或物理因果确实无法成立时，才最小幅度降级，并保留原设计的核心信息效果。简单任务不为追求“创意”强塞奇观。
- **每个明确分镜都有前置摄影机描述**，含快切组内每个子镜。最终时间轴优先按“景别＋构图关系（有明确作用时）＋机位/观察方位＋运镜”写成一个紧凑摄影短语，放在该镜人物/产品动作之前，再写动作、空间关系与变化。构图优先用可见关系（人物偏左、右侧留白、前景框景、对称轴、斜线动势等）；黄金分割、三分法等术语只有确实指导画面时才用，不逐镜机械套用。运镜必须和事件因果耦合：动作／视线／遮挡／形变触发镜头，若运动由动作触发，前置短语中明确“人物抬头时镜头同步上摇”等关系；镜头结束时必须新增可见信息。位移、视线转移、空间揭示分别选跟移、摇镜、后拉，形变传播优先让镜头跟随变化前沿。逐镜同时快速判断画面是否存在可利用的真实近景层；尤其在地点变化、大空间展开或新区域揭示时，若门框、人物肩背、柱体、植物、家具、车辆、布料等本来就在场景中，优先让摄影机借其产生近远不同速度的视差或短暂遮挡，再由遮挡边缘移开揭示新信息并在可读位置收稳。没有合理前景就不强加。最终只把这层关系压成对应分镜动作句中的一小段，不另列“前景／构图”栏目。固定机位用于必须让观众连续看清异常过程的画面。
- **摄影机与视觉成像基线是常驻能力**：任何新写／重写视频 Prompt 都必须读取并执行 `references/camera-light-quality-baseline.md` 的 Capture Baseline。后台每次固定完成同一次 **Visual Surface Pass**：真实摄影透视与运动模糊 → 人物/产品/场景材质差异 → 光与材质的局部受光/高光反馈 → 颜色分工与远近层级 → 景深随信息变化 → 构图/前中后景是否帮助当前信息。五项视觉判断每次调用都必须经过，但不是五个输出栏目；最终只把真正改变画面的最短可见词组融进总控或对应分镜，例如“皮肤保留轻微油脂高光”“玻璃杯沿冷亮反射”“远景偏冷降对比”“前景门框虚化掠过”。禁止逐镜复述完整套餐。复杂布光、设备与高级光学仍按需展开；用户明确的手机、DV、监控、实验失焦等媒介优先。
- **默认多镜视频平均约1–3秒一切**，在动作接点、新信息或反应处切，不等长切。相邻非特写镜头按相隔景别衔接；每次切镜改变观察角度大于30°，留在同一轴线侧。特写只豁免相隔景别要求，不豁免机位与连续性。切镜细则归 `references/director-information-control.md`。
- **剧情对白不是关键词队列**：有角色对话时，大多数台词保持自然口语意群，并承接上一句或上一动作；1–2词反应只作少量节拍，不能连续用“Really? / Fine. / Sure.”这类碎片凑节奏。时长冲突先删重复意思／重复视觉，不把全部句子削成单词。
- **连续与容量是交付条件**：每镜先继承上一镜的人物位置/朝向、道具归属/接触、目标位置、相机轴侧/观察方向和动作完成态，再设计动作及机位；逐段检查动作和台词所需时间，两人对白合并计算，预留交接与任务所需结尾时间；完整收束默认约1秒，明确悬念/继续动作/跨段接力时不强制停稳。超载先精简或重排，不能靠“高速、流利”强塞。明确的一镜到底、固定镜头、慢片或其他用户约定优先，不强制套默认切镜密度。

## 2. 工作链路

`锁事实 → 确定商业目标/广告类型（商业任务） → 定义全片导演意图与风格/节奏DNA（所有任务，商业保留六项） → 确定 Hero Idea / 主记忆点 → Creative Pass 设计事件与镜头关系 → Execution Gate 校验时长/素材/空间物理 → 逐镜继承完成态 → 景别/机位/短运镜 → 完成态交接 → Prompt压缩 → 逐对验收`

1. 锁交付类型、模型/平台、时长/画幅、参考职责、人物/产品/空间事实、准确台词/文字及禁项。已给的信息不重复问；只缺真正改变任务的信息才问。
2. 选一个主任务：剧情、产品证据、表演、环境奇观、动作运镜或返修。商业任务先区分广告类型与脚本类型，再分别确定整体调性、色彩风格、光影氛围、BGM/音频氛围和全片视频节奏特征；这些是导演总控，不是分镜摘要。非商业任务同样先锁成片身份、观看体感及支撑它的具体视听规则，按复杂程度展开。随后确定一个 **Hero Idea / 主记忆点**：它可以是大胆镜头，也可以是安静但独特的表演、关系揭示、构图、产品证据或声音落点；不要求每条视频都有奇观。Creative Pass 先把这个核心设计做清楚，再进入规则校验。路由是并列勾选项，不得命中第一项后停止，也不为“可能有用”加载全部模块。
3. 写/重写Prompt必读 prompt-compilation-and-consistency.md、spatial-handoff-lock.md、camera-light-quality-baseline.md 与 output-contract-and-validation.md；商业广告任何时长都读取 direction-routing.md 与 rhythm-function-control.md，先建立广告类型、整体调性、色彩风格、光影氛围、BGM/音频氛围和全片视频节奏特征；完整创意再读取 tvc-full-workflow.md。每次先过空间接力锁与 Capture Baseline / Visual Surface Pass，简单单镜也不能跳过材质、受光、色彩、景深与构图判断，但这些判断必须被压缩进既有提示词语句，不因此增加五套栏目或逐镜画质套餐；高风险移动自动启用固定观察走廊。抽象目标先编译，不直接传给模型。两镜以上继续读取镜头、节奏与连续性对应模块；有对白必读声音模块。
4. 进入 Execution Gate 后，每镜执行 Per-Shot Spatial State Compile，并先过 Spatial Handoff Lock：继承全员完成态，明确本镜谁移动、谁原地；跨区域／往返／一动一静时固定高风险运动段的观察方向，抵达后近景保留一个同地地标或受光证据，再选景别、机位与短运镜，并顺手检查空间层次是否能自然参与镜头运动；大场景变化若存在合理近景层，优先把“近景视差／短遮挡 → 新空间揭示 → 落幅”并进该镜正文。把镜尾全员状态交给下一镜。**发现风险时先修路径、观察位置、切点、动作拆分、遮挡或时间分配，不先替换 Hero Idea。** 切点和时间预算同步校验，台词可跨镜作声音桥，节奏功能留在后台。
5. Prompt 编译时执行 `references/prompt-compilation-and-consistency.md` 的 Creative Preservation Gate：规则只保留必要控制，不能把已成立的主记忆点压成通用安全镜头。交付前读 `references/independent-judge.md`，同时检查技术失败和创意侵蚀；只修失败部分，随后复核前后接续。文字通过不等于成片通过。

### 路由表

| 任务信号 | 读取模块 |
|---|---|
| 新写/重写Prompt、压缩、前后矛盾 | `references/prompt-compilation-and-consistency.md`、`references/spatial-handoff-lock.md`、`references/output-contract-and-validation.md` |
| 所有新写/重写视频Prompt | `references/camera-light-quality-baseline.md` 的 Capture Baseline / Visual Surface Pass；常驻检查材质差异、光×材质响应、颜色层级、景深信息层级与构图空间层次，最终融合输出；复杂灯光不自动展开 |
| 光影/质感/摄影明确为主任务或返修目标 | 在常驻基线上展开 `references/camera-light-quality-baseline.md` 的 Lighting / Advanced 层；必要时再读 `references/cinematography-toolkit.md`、`references/visual-quality-diagnostics.md` |
| 抽象词、动作不落地、状态升级 | `references/state-change-compiler.md` |
| 商业任务、广告类型、整体调性、色彩风格、光影氛围、BGM/音频氛围、产品事实/比例、购买犹豫 | `references/direction-routing.md`、`references/commercial-contract.md`、`references/product-preflight-and-category-routing.md`、`references/decision-driven-ad-creative.md` |
| 商业广告全片节奏特征、情绪曲线、转折/爆发/停留/释放 | `references/rhythm-function-control.md`；30秒及以上叠加 `references/tvc-runtime-control.md` 或 `references/longform-rhythm-and-retake.md` |
| TVC完整创意、品牌世界与视觉定调 | `references/tvc-full-workflow.md` |
| 首屏停留、强Hook | `references/golden-3s-hook-engine.md` |
| 多镜、连续节拍、参考反推、节奏调性/呼吸 | `references/director-information-control.md`、`references/rhythm-function-control.md`、`references/continuity.md` |
| 剧情对话、关系戏、人物目的/认知变化 | `references/drama-performance-control.md` |
| 已有剧情需细写微表情/FACS | `references/facial-expression-action-library.md` |
| 多人换位、正反打、交接、复杂空间 | `references/spatial-handoff-lock.md`、`references/spatial-optics-physics-control.md`；跨镜再叠加 `references/continuity.md` |
| 复杂运镜、动作戏、一镜到底 | `references/director-camera-attention.md`、`references/physical-reality-lock.md`、`references/continuity.md` |
| 长片直出、跨生成片段、累积损伤、连续动作恢复 | `references/continuity.md`、`references/longform-rhythm-and-retake.md` |
| 构图主次、关系揭示 | `references/camera-composition-decision-layer.md`、`references/composition-story-engine.md` |
| 摄影媒介/设备身份 | `references/camera-identity-selection-engine.md` |
| 具体摄影光学方案 | `references/cinematography-toolkit.md` |
| IMAX/UE5/Octane/VFX等质感栈 | `references/visual-quality-stack.md`；只选有职责的一项或少量组合 |
| 实拍可信度、塑料感、失重、景深失控、环境空洞 | `references/physical-reality-lock.md` |
| 模糊、过锐、脏灰、压缩/输出问题 | `references/visual-quality-diagnostics.md` |
| 写实+异常、产品世界化 | `references/grounded-surreal-product-spectacle.md` |
| A→B连续变形 | `references/visual-transformation-spectacle.md` |
| 真实场景＋不可能变化、虚实结合、AI原生视觉事件 | `references/aigc-native-visual-event-design.md`、`references/grounded-surreal-product-spectacle.md` |
| 物体/屏幕接管画面转场 | `references/physical-takeover-transitions.md` |
| 随拍、纪录、家庭录像、延迟追拍 | `references/observational-camera-authenticity.md` |
| UGC/生活分享/原生产品体验 | `references/ugc-ad-rules.md` |
| 食品/味觉/蒸汽 | `references/food-flavor-direction.md` |
| 选角、妆发、美感 | `references/casting-and-beauty-direction.md` |
| 品牌宣言/主题蒙太奇 | `references/brand-manifesto-montage.md` |
| TVC完整创作/生产/长片 | `references/tvc-full-workflow.md`、`references/tvc-production-operations.md`、`references/tvc-runtime-control.md` |
| 配音、精确台词、发音返修 | `references/voiceover-control.md` |
| Seedance工作流/能力边界 | `references/seedance-2.5-workflows.md` |
| 常见故障/跨工具交接 | `references/design-rules.md` |
| 片型/创意主次冲突 | `references/direction-routing.md` |
| 阶段、直接输出、用户操作约定 | `references/user-operating-contract.md` |
| 规则维护、归属冲突 | `references/rule-governance-and-module-routing.md` |
| 群像与多角色连续 | `references/ensemble-continuity.md` |
| 长片节奏与返拍 | `references/longform-rhythm-and-retake.md` |
| 风格化美妆UGC | `references/stylized-social-beauty-ugc.md` |
| 视听语言诊断、广告节拍画面化 | `references/visual-language.md` |

## 3. 最小编译

- 全局只定义一次主体/产品/参考、必要固定拓扑和持续声音；后台每镜运行空间接力锁，动态站位、朝向、运动者／静止者、接触和相机关系只把影响本镜的最小继承信息编入各镜，不另附空间位置锁。没有参考图时不假称已锁定参考；不用旧项目品牌、人物或价格填空。
- 每镜先在后台锁定“谁在何处、如何运动、与谁/什么发生关系”，再选择真实可执行的摄影机位置；最终输出时优先采用“摄影机短语在前 → 主体动作在后”的顺序，让模型先建立取景方式，再执行表演与事件。关键交互保留接近、接触、响应和完成态，不逐指逐厘米展开；若某个非常规镜头／事件承担 Hero Idea，压缩时必须保留它的触发、核心变化和落幅，不能压成泛化的“镜头跟随/缓慢推进”。
- 商业广告必须输出六项简洁、互不重复的全片总控：【广告类型】明确商业类别；【整体调性】确定审美身份、人物/产品气质和情绪姿态；【色彩风格】说明主辅色、冷暖与饱和度/对比关系，保护肤色和产品固有色；【光影氛围】说明有来源的主光、方向/软硬及明暗层次；【BGM/音频氛围】说明配乐类型、可听节奏/音色、与对白及关键音效的关系（指定无配乐或无声时明确尊重，不擅自加音乐）；【视频节奏特征】概括全片能量/情绪曲线、转折、停留、释放和收束，不写逐镜动作清单。非商业任务不强制套六项，但必须有全片导演意图；复杂任务可按风险增加必要的物理、空间、摄影和连续性控制。摄影/媒介成像仍由 Capture Baseline 决定，不因独立总控而重复材质/灯光套餐。
- 默认只交规格、商业任务的六项短总控、必要锁定、逐镜时间轴及必要局部声音；四个视听维度各用一条有效信息，不在时间轴或末尾【声音】段重述全局设定。准确对白放实际时间窗一次；不再附重复的镜头流、产品露出表或第二份情绪曲线；全片节奏只在【视频节奏特征】出现一次，逐镜只写该镜动作、切点和局部声音变化。
- 表情用短动作链：“停手—复核—抬头”“缩肩—放松—轻呼气”；细演或特写任务才展开表情库。
- 主体和动作清楚后，只补当前明确风险的一条最短真实性修正；没有风险就不加。必要接触和状态因果不能以“补丁只能一条”为由删掉。
- 每次写/重写Prompt都执行 `references/camera-light-quality-baseline.md` 的常驻 Capture Baseline / Visual Surface Pass：材质、受光、颜色、景深、构图每次都判断，但最终只留下当前画面真正需要的最短词组，融合进总控或对应镜头，不单列“材质层／光层／色层／景深层／构图层”，也不逐镜重复套餐。复杂光影／设备／光学只有明确影响当前画面时才展开。设备名必须有可见职责，不堆ARRI、IMAX、UE5、8K等词包；主体未写清前不加光学装饰。
- BGM/音频氛围在商业总控中单独写明音乐类型、节拍/音色、情绪功能以及人声压混或关键出入节点；时间轴只补与画面动作耦合的局部变奏、Foley/SFX和环境变化。明确无配乐时可写“无BGM，仅现场声”，无声片则写“无配乐/无音效/无人声”；不可为了填栏擅自加音乐。

## 4. 输出与维护

默认一版最佳成品；用户只要Prompt就不外显分析。指定格式优先，但仍去重并执行容量检查。局部返修保留未失败的事实与设计，不重做整片。

维护先找规则归属，修改旧模板与冲突示例，禁止只追加口号。运行现有结构检查与相关 evaluation-cases；基础空间编译回归见 `evaluation-cases/per-shot-spatial-state-regression.md`，固定观察走廊／运动所有权／到达锚点回归见 `evaluation-cases/spatial-handoff-lock-regression.md`，常驻摄影机／成像基线回归见 `evaluation-cases/lighting-and-format-cases.md`，Hero Idea 保护与“风险≠自动降级”回归见 `evaluation-cases/director-and-quality-cases.md`，广告类型/调性/色彩/光影/BGM/全片节奏特征回归见 `evaluation-cases/advertising-style-rhythm-profile-cases.md`，摄影机前置语序/景别构图运镜回归见 `evaluation-cases/shot-camera-first-timeline-regression.md`，AIGC原生视觉事件／镜头耦合／自然对白回归见 `evaluation-cases/aigc-dialogue-camera-regression.md`。导演意图、因果密度、跨段接续与开放式结尾回归见 `evaluation-cases/director-intent-continuity-regression.md`。未实际生成，不宣称成片效果已经验证。
