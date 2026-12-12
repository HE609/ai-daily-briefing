# 研究地图：空间智能与通用 AI（持续更新）

## 2026-12-12 地图快照

窗口2026-12-09 09:05—2026-12-12 09:05，Asia/Shanghai。十篇10日UTC提交／11日公告新预印本，加OpenAI 11日GPT-6.3 Astra与10日CryoAnalysisBench。初轮官方索引遗漏在broader-web兜底恢复，记Retrieval Failure；TouchWAM昨日已入池且无实质新版本，属Selection，不按媒体日期重定发布。


持续地图保留 World Models／Dreamer、JEPA、NeRF／3DGS／VGGT、OXE／DROID、RTC、GenSim、GEPA 与 MLE-bench 等参照。今天新增的链条是：**现实尺度证据 → 持久且共享的状态 → 接触与执行时序 → 可验证练习 → 跨阶段研发 → 外部产物验收**。每项工作只覆盖部分环节，尚无系统证明整条链已闭合。

| 问题分类 | 今日工作与近期趋势 | 未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 米制空间监督 | MAGE 检索现实尺子并蒸馏尺度 | 标注接受率低，错误先验与几何误差耦合 | 以风险—覆盖—成本评价可拒绝的空间数据引擎 |
| 持久／共享世界 | DONK 联合状态生成；PersistentMem 保留观测来源 | 自洽状态不一定真实，旧记忆可能压制变化 | 用独立状态和干预检验跨视角一致、变化更新与可编辑性 |
| 可组合物理 | PhysDuo 从双体接触扩展多体 | 同时接触、顺序偏差、旋转和长时漂移 | 组合图上的处理顺序不变性及外部分布稳定性 |
| 人机动作对齐 | GAS 学命令—状态残差 | 换手／控制器失配，数据量与人力收益混杂 | 固定人力与条数两轴研究有效动作监督 |
| 生成练习环境 | PhysHow 用负例和专家检查扩任务 | 自编规则与验收器可能共享漏洞 | 把生成者、求解者、验收者分离并植入已知作弊 |
| 实时世界模型 | WM4VLA 对齐预计执行时刻 | 延迟改变预测时域，单帧缺速度与共享 GPU 竞争 | 以完整时延分布优化预测、调度及控制收益 |
| 视频物理评测 | AoT 审计拆开语义和压缩线索 | 评测协议可能把编码痕迹当时间知识 | 编码不变的时序能力测试及真实任务相关性 |
| Agent／持续研发 | MFL 交接；ASSAY 成对干预；Astra 长时执行 | 局部改进未必通过下游、长预算不等于高效率 | 阶段收益保留、因果编辑效果与统一总成本 |
| 科学产物验收 | CryoAnalysisBench 对照专家结构 | 自报高质量仍可能结构错误，案例有选择性 | 对自评与外部验收分歧建立早停、复核与回退策略 |

## 今日研究机会与轻量验证

1. **空间监督的“信心很高但尺子错了”。** 30 场景留出真实尺寸，分别植入型号错、尺寸分布偏和深度局部变形；评价尺度误差、拒绝率与校准。论文机会是识别数据引擎何时可靠地拒绝，而非只追平均深度精度。
2. **同一世界状态的独立验收。** 两个视角、五次状态编辑，再加入真实物体移动和错误旧记忆。分别验收状态真值、图像状态一致、跨视角一致与变化跟踪；模型内部共享一个错状态不能算物理正确。
3. **预测是否抵得过它带来的额外等待。** 在固定策略与 GPU 资源下交叉预测器耗时和观测延迟，比较不预测、匀速外推、小预测器；测完整 P95、错误预测后的恢复及每分钟净成功任务。先日志回放，再少量闭环。
4. **“自改有效”的最小因果证据。** 从可快照环境导出 20 个失败状态，固定候选改动、模型和预算，在同状态成对重放，在新状态验收。另将产生的产物交给下一阶段，测局部收益是否保留；这是 ASSAY 与 MFL 的连接点。
5. **视频时间知识的便宜负对照。** 用 20 条授权视频分离语义方向、编码方向与音画同步；冻结表征和相同 probe，检验能力排序是否稳定。比扩大数据规模更早发现评测捷径。

上述均为本期提出的待检验设计，没有在本轮运行。优先做第 5 项或第 4 项；它们能用小样本检验评价是否可信，再决定是否投入大训练。

### 资源与证据跟进

MAGE代码占位、7.1%单图接受率；DONK实际42.1GB含媒体/模型，Apache代码与CCBYNCSA模型分开，26.7FPS为编译流水吞吐；PersistentMem重访强但WorldScore53.90低于58.12，专属资源未确认；PhysDuo新论文/代码与旧checkpoint分开，最大1219物体是展示，数据约201.6GB许可需核查；GAS等人力87.5vs65但等条数50vs65、控制器特定、生成头显著性不足；PhysHow91.7%只12指南、规则物理、CodeComingSoon；WM4VLA31.3ms仅WM、真机端到端144.71ms、31/50vs26/50，38.35GB混合上游许可；AoT98to2仅特定probe编码条件，代码无独立LICENSE；MFL3.4%=2/58达专家门槛、5/7可用聊天模型、8GPU54h，非自主RSI；ASSAY只有README、5.6为混合指标分差、rollout不等于总成本；Astra官方原生音视频/24h额外预算、网球为生成视频，无真值轨迹误差；Cryo均值reward.47、超过60%重建失败外观、完整100任务包未确认。

本轮没有GPU训练/推理、付费API、仿真/真机或大资源下载；所有数值均作者/官方。已入池Selection包括MIRACLE、TouchMeter、PyRUA-Coder、OpenSauce、SoPhy、Dwell3R、PhysCoder、AssetWeave、流式3DGS、PicoVMs；TG-WGI-RSI新闻不足以证明窗口新结果。先做编码方向负对照或同状态成对重放。

## 2026-12-11 地图快照

窗口2026-12-08 12:50—2026-12-11 12:50，Asia/Shanghai。最新可读取arXiv公告为10日。WorldCal／HWM-0以及Steer-S1此前资源未入池，本次明确作Retrieval Failure回补；VR4WAM昨日已在候选池，未展开为Selection；昨日重点无新证据不重复。今天连接现象校准、渲染迁移、WAM表征、人类视频、ICL与独立验收。

### 领域连接与问题分类

持续参照包括 World Models／Dreamer、JEPA、NeRF／3DGS／VGGT、Open X-Embodiment／DROID、Code as Policies、DAgger、Reflexion／GEPA、RE-Bench。今天的联系是：**真实现象分布 → 可编辑场景与外观 → 控制相关表征 → 人机对齐 → 可用上下文 → 独立验收的持续改进**。各工作只支持其中部分环节，没有一个系统已经证明整条链成立。

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 物理／运动校准 | WorldCal 将终点、路径和条件分布分开 | 低下界可能是弱判别器；编码器决定可见现象 | 用已知干预校准检测力，再研究分布分数与策略风险的联系 |
| 生成渲染与 sim-to-real | RobotDLSS 固定动作只变外观；PolyGen 走向可用拓扑 | 视觉改善不自动修复动力学，长时外观仍漂移 | 外观／几何／动力学分层控制，测策略排序和真实收益 |
| 持久空间与 real-to-sim | WorldScape 版本状态；AHa 工具反馈；Aion 连续时间 | 内部一致不等于真实，外部几何误差会传递 | 对更新冲突、遮挡几何、异步观测做独立真值验收 |
| WAM 视觉状态 | VR4WAM 比较重建、语义、几何与视频空间 | 域内损失与域外成功不一致，编码成本不同 | 固定接口／预算，测分布变化与辅助预测的净收益 |
| 人类／机器人数据 | Lend Me Your Hands 与 HWM-0 扩大人类来源 | 标注质量、相机、损失权重及后训练相互混杂 | 按有效接触和信息覆盖计量数据，报告标签成本与后训练贡献 |
| ICL 与可指导执行 | BRIDGE 绑定示范；Steer-S1 对齐空间指导 | 上下文错误、检索相似度和低层覆盖仍制约泛化 | 以配对破坏、错指导和新任务迁移检验实际信息使用 |
| 接触与技能复用 | DaP 将示范转成可组合片段 | 符号兼容不保证接触可达，开发预算尚未统一 | 比较片段库、策略与 Agent 的接触覆盖及全成本 |
| Agent／自进化 | RDE 检验跨日文件；Anthropic披露组织加速 | 重复任务记忆与迁移不同，内部归因缺反事实 | 冻结验收、留出场所、阶段交接和净有效发现评价 |

### 研究机会与轻量验证

1. **终点保持、路径变化的评测负对照。** 从二十条真实轨迹开始，植入路径抖动而保持终点，再独立打乱上下文。测试终点指标、路径判别和任务执行是否给出不同结论，记录样本量与分类器容量曲线。先证实评测能发现已知错误，再评价模型。
2. **渲染收益是否来自“更像部署场景”。** 固定两场景、同一仿真动作、同一策略训练预算，比较原图、纹理随机化、参考重渲染；增加错误参考条件。先测边界偏移、遮挡与动作变化，再做配对真机验收，独立保留动力学参数。
3. **人类数据的最低有效监督。** 在小子集中交叉两档学习率、手部动作有／无、相机运动条件有／无；后训练再统一 masking。统计留出动作误差、域外任务收益、标签成本，避免把 17.5K 小时的总量直接当成因果变量。
4. **ICL 是否真的使用示范映射。** 二十任务各提供正确配对、同任务错配、跨任务图像、错动作四类上下文，固定检索与 token 数。把“看到了相关任务”与“利用输入—动作对应”分开，再测试新增训练目标是否扩大可迁移能力。
5. **持续改进是否可迁移。** 单场所三天保留／清空工作区，再接一天新布局，用独立状态验收统计旧任务、新任务、误记规则和单位成本成功数。HarnessWorld 的多步候选编辑预测也可作为候选选择器，但先用冻结任务与真实执行验证预测排序，不能只相信它预测的分数。

上述是待检验的通用研究设计，本轮没有运行这些实验。优先做第 1 或第 4 项；两者无需先重训大模型。

### 资源与证据跟进

WorldCal论文待发、散度下界非SR、DROID非未见；RobotDLSS推理+4.85GB组件、需FLUX、DINO许可/数据ODC-BY，单H100短边256的14.5FPS；WorldScape定性showcase非无限时长物理真实性；AHa早期代码+新论文，外部几何与精确深度消融分开；VR4WAM域外均值不等于所有扰动获胜、24K私有数据未开；Lend默认LR与附录1e-5结论不同、预训练零robot但后训练需要robot、只开放两来源3153h标注229parquet约47GB；BRIDGE真机63.2为进度分、Code Coming Soon；DaP40/50但评测前真机开发、完整代码未确认；Steer三份74.44GBcheckpoint、RoboDojo41.67分/34.24SR；HWM预览108.2Kh/98.9Kh人类、进度75.75但SR28/80低于GR00T30/80，仓库仅说明/报告且许可未明；RDE每天场景重置、跨天文件/用户记忆保留、13.2只局部消融；Anthropic内部趋势与归因和69%情景份额分开，无完全自主RSI证据。

Aion/RobotArena360/APE/DejaWorld/AMODE/Atom/Phycoder/OOD-RL/HarnessWorld为已入池Selection；DexWAM6日首稿不因10日转述改日期。BFL10日收购、9日Video、腾讯PolyGen9日均已追踪，WorldMechanics/Fujitsu/MIT新闻保留性质。没有GPU/付费API/真机仿真复跑或大文件下载。

## 2026-12-10 地图快照

窗口2026-12-07 09:00—2026-12-10 09:00（Asia/Shanghai）。七篇8日UTC提交、9日公告新稿。Vega官方8日发布与Kairos 7日数据公告／8日资源同步此前未入池，为Retrieval Failure回补；Skild 9日新部署披露在本轮兜底恢复，FlowDPG保留6月首稿／9月修订日期。GENESIS 2.0官方9日发布；昨日十二重点无新证据不重复。

持续地图保留 World Models／Dreamer、JEPA、NeRF／3DGS／VGGT、ACE、OXE／DROID、DAgger、actor-critic、Reflexion／GEPA 和 RE-Bench 为参照。今天新增的连接是：**可测量空间 → 可操作场景 → 可更新共享状态 → 接触闭环 → 可迁移动作 → 经验证的改进**。每篇工作只覆盖若干环节，尚无整条链已成立的证据。

| 问题分类 | 今日工作与趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 空间重建／定位 | Vega 将 neural map 与定位／重建连接 | 米制几何与材料、变化更新未统一 | 同地图定位、变化检测与接触参数不确定性评价 |
| real-to-sim／生成仿真 | SimNet++ 程序化实景，GENESIS 分支场景 | 通过检查不等于真实动力学；反事实可能漂移 | 独立激励、跨求解器、单变量分支一致性 |
| 持久空间世界 | Twin 显式状态；AptMem 历史信息压缩 | 幻觉写入、旧状态覆盖、长期累积错误 | 将状态真值、记忆读取与渲染错误逐层归因 |
| 接触与异步控制 | TouchCompass 协调快速反馈和慢预测 | 传感器／本体迁移，反馈延迟与恢复数据混杂 | 固定数据预算，对时延和控制频率做交叉实验 |
| 人机／跨本体对齐 | MoBridge 分离身体与相机；Kairos 指令树 | 视频运动保持是否变成可执行策略收益 | 冻结视频／动作预算，测迁移语义、可达性与任务收益 |
| RL／部署自改 | Skild 从真实尝试改进 flow policy | 重置／奖励／旧技能成本不清，缺外部复核 | 以每小时净成功量和旧技能保留评价在线学习 |
| Agent／验证器 | RVD 显示生成进步可能被选择瓶颈吞掉 | 没有可审计反馈时如何学习选择 | 冻结候选池、一次性 gate、留出任务迁移 |
| 评测基础设施 | WorldAA 区分四类用途与覆盖范围 | 总分受协议、judge、覆盖和权重影响 | 协议敏感性、成本与可靠性共同报告 |


### 研究机会与最小验证

1. **共享状态的错误传播。** 两场景、两个视角、五次连续物体移动。分别记录几何估计错、错误写入、拒绝有效更新和渲染错，增加“B 看见旧状态后覆盖 A 新状态”的冲突条件。先做无训练的确定性状态管线，再研究视频模型接口，避免将好看的重访当成状态正确。
2. **真实场景的物理可辨识性。** 五个对象同时保留多个质量／摩擦假设，使用未参与拟合的轻推／关节激励验证。主结果是可区分参数集合及下游策略排序变化；静态照片无法唯一决定的量应报告区间。
3. **触觉反馈的时间贡献。** 固定成功／恢复数据量，比较只改执行、只调预测和协调两者；同时注入 0／100／300 ms 观测延迟。先在日志中测块边界跳变、过度修正与触觉误差，再用少量硬件试验测完整任务。
4. **潜动作的“可迁移”验收。** 少量身体运动×两种相机运动×两本体，保留初始状态与标签来源。除了视频／TCP 指标，增加可达性、碰撞和固定预算下的小策略学习测试，验证收益是否超出视频重建本身。
5. **验证器是否成为自改瓶颈。** 20 任务×8 候选×两个生成阶段，先固定池比较规则、self-judge 与轻量排序器；把提交后反馈严格留在训练侧，用新任务验收。报告 coverage、实际正确率、选择遗憾和全成本；没有 headroom 时转向改生成或任务覆盖。

这些机会是待证假设与最小实验设计，不是本轮已运行的结果，也不要求先具备大型训练集群。


### 资源与证据跟进

Vega定制集成、2027年1月计划通用可用，公开榜单读取未见Vega条目；SimNet++代码／数据待发且物理表3与邻文冲突，物理参数为推断，约一成零样本pick；Twin代码待发、一次状态更新非无限持久，自动CRS与人审κ=.34；AptMem主干冻结、固定头分配、bank非严格常数，性能与质量驻留协议不同；Touch代码仅文档、数据manual gate外链、HF无模型权重，73.75是混合任务分非SR。MoBridge真实38.58GB组件及代码，仍需Wan/DINO/VJEPA/标签；Kairos实际1480Parquet约29.32TB、26K+小时不是200K小时全预训练，树标注CC BY-NC4.0且视频按源许可，模型Apache不覆盖数据。Skild部署吞吐为客户目标比例，25例88到92只有一个样本，不宣称显著。WorldAA Apache代码实际结构可见，judge/接口/覆盖权重需固定；RVD SWE提升不显著，未确认adapter/冻结池；WeRide专有无论文／权重／代码／数据，行为分布非逐例反事实真值。

Selection：StateWAM/JanusWorld/RayMem/GeoCompass/CoEvoDAgger/VLA-HIL/WholeDex/RSI-Exam/SkillOpt-GDP/代码审计等已入池。RSI论文80 vs仓库88需版本固定；Scale2Act摘要占位符不推重点。OpenAI8日update-aware reasoning官方报告入跟踪；RM-1公司9日发布缺分母与方法；Crashtral官方3日视频为窗口外，不重定日。无训练／GPU／付费API／仿真真机／大文件下载；Kairos只读小JSON。

## 2026-12-09 地图快照

窗口2026-12-06 09:00—2026-12-09 09:00（Asia/Shanghai）。新增八篇7日UTC提交、8日公告稿；Atlas与GEN-1.6官方8日技术发布，Spirit按7日代码/权重纳入，保留2日文章原日期。HappyWan官方8日发布在broader web兜底回补。Spirit上期未入池和HappyWan初扫遗漏单列Retrieval Failure；其他已读候选属Selection。

持续参照保留 World Models／Dreamer、JEPA／DINO-WM、NeRF／3DGS／VGGT、OXE／DROID、MimicGen、Code-as-Policies 与 RE-Bench。今天新增的联系是：**统一视觉世界 → 可操作资产与交互覆盖 → 策略收益 → 更高效的学习过程 → 可继承且有效的改进。** 各工作覆盖其中部分环节，不能拼接成一个已获验证的通用系统。

| 问题分类 | 今日工作与近期趋势 | 未解决 gap | 可形成论文的机会 |
|---|---|---|---|
| Spatial Intelligence／3D-4D 世界 | Atlas 统一重建与生成；WorldRender 学 proxy 与重访 | 外部相机／尺度、几何真实性和生成多解性未统一 | 固定相机与观测量，研究已见区域守真、未见区域不确定性 |
| Generative simulation／资产 | RoboCodeVerse 用交互反馈生成关节资产 | 有效资产、可达操作与真实材料仍有距离 | 用机械臂、跨求解器与受控激励检验操作验证器迁移 |
| 跨本体／数据对齐 | ReEmbody 以关系契约连接源证据和目标执行 | 人工契约、场景拟合与接触证据的贡献混杂 | 量化准备成本、契约覆盖及不熟悉本体的失败归因 |
| 世界模型与 RL | RoboWorld100 扩展 play 并检验 DSRL | 视频评分与真实接触、分布外策略收益不一致 | 用固定真实测试区分预测改善、评价校准和策略改善 |
| 人类视频／WAM | WE-Dream 潜动作预训练、训练时预测视频 | 现有手型／本体有限，动作潜码是否保持效果语义未知 | 固定视频与更新预算，对比潜码、手姿和动作自由预训练 |
| 数据与算力效率 | Spirit／GEN-1.6 把质量和预训练引擎作为变量 | 误差与完成率、计算量与墙钟、数据量与质量未完全拆开 | 构造多指标 scaling 曲线，报告全流程成本与失败任务 |
| 长时规划／视频记忆 | Short Hops 与长视频参考生成 | 潜距离不代表可达步数；视频一致不代表状态更新正确 | 图边可达性校准、变化后正确遗忘与历史使用干预 |
| Agent／自进化系统 | RSI4S 分离自改与迁移；Armil 检查改进继承 | 固定验证器有限，自改收益不稳定，数值错误可能累积 | 研究与基础设施的冻结评价、跨代正确性和收益保持 |

### 研究机会与最小验证

1. **统一世界模型的输入公平性。** 从两张公开场景开始，固定 2／8／32 视图、相机误差和尺度提示。分别评估已观察表面、遮挡区域、多次生成不确定性与重访；把额外深度和姿态的收益从模型本身收益中拆开。优先得到可复用协议，再考虑训练。
2. **可操作资产的验证器迁移。** 十个关节资产、两种求解器，增加完整机械臂与少量外力／摩擦扰动。比较静态合格、无臂夹爪操作、完整机械臂操作三类通过率；主要结果应是误接纳、拒真和下游失败，不能只报生成资产数量。
3. **世界模型收益的三个层次。** 两任务、固定成功示范／Play 数据量，独立测视频与动作误差、真实策略排名、策略学习后的留出成功率。训练用进度模型与最终验收分开，防止优化同一判分器把收益放大。
4. **远程 JEPA 规划诊断。** 二十个长目标，同时替换动力学与目标函数，比较直接规划、潜距离图和计边图。先判断目标不可达、图边错误还是局部模型失败；这是今天最小、最清楚的启动实验。
5. **跨代改进的净收益。** 两个小研究任务、五随机种子，固定总时间／token 和冻结验证器，比较固定改进器、自改改进器与独立重启；额外保留一次未见任务迁移。基础设施侧用小矩阵做三代错误继承试验，把搜索／验证成本计入净加速。

### 资源与证据跟进

Atlas计划2027初代码/权重；WorldRender代码公开、LoRA gated、benchmark401、完整数据待发，论文和仓库基准值略异需固定版本；RoboCodeVerse 19849生成池非全部通过，实际资产分片及两份21MB点云策略；ReEmbody四阶段源码/四示例不含下游π0.5训练；RoboWorld100计划12月下旬代码/数据。WE-Dream gated分片/G1数据可见但人类预训练数据入口仅说明，Hub早于论文；Spirit两份10.64GB实际权重不等于完整训练配方；GEN未公开算法细节；Short Hops需固定上游版本；RSI4S多数单次四小时，L4无显著净收益不证明所有RSI无效；Armil开源Aritheia并非整套闭环，速度排除搜索验证成本；HappyWan45秒/70参考为官方功能主张，不是物理一致性独立证据。

GigaBrain-0.8媒体8日发布进入候选但公司页空壳，一手版本材料不足为检索证据缺口。G0.7官方11月24、GigaWorld-Policy论文11月30不因转载重记新日期。UniWAVE/ContactForge/AnyWM/SpaVLA/VidPhysOracle/NeuRobot/DejaVuBench/ResearchWorld已读候选待后续展开。无GPU训练/推理、付费API、仿真/真机复跑或大型权重下载。

## 2026-12-08 地图快照

窗口2026-12-05 09:00—2026-12-08 09:00（Asia/Shanghai）。按7日arXiv新公告纳入8篇4日UTC提交稿，保留提交日期，不声称72小时首次公开；新增6日Mini-Frontier-Lab官方开源报告和7日Anthropic科研RCT。MFL上一期未入池为Retrieval Failure回补；Amazon FAR-1（4日）与fauna-lab（2日）保留窗口外原日期、历史漏检记录。上一期八项重点无新证据不重复。

持续参照保留 World Models／Dreamer、JEPA、NeRF／3DGS／DUSt3R／VGGT、PhysGaussian、Open X-Embodiment／DROID、DAgger、Code-as-Policies 与 RE-Bench。本期新增连接为：**几何状态与外观记忆 → 历史事件 → 可检验动作表征 → 训练／开发交付 → 最终任务与研究产出**；各论文覆盖不同环节，没有单个系统完成整条链的证据。

| 问题分类 | 今日工作与近期趋势 | 未解决 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久空间与 3D／4D 世界 | Onto 先几何后外观，Re-Aim 另查控制漂移 | 深度／姿态外部条件与模型本身贡献混杂；外观保持会冻结动态纹理 | 在同输入下分解几何、记忆、反馈收益，检验状态变化后的正确遗忘 |
| 重建与 generative simulation | ReGIC 双向协调对象和背景 | 沉降稳定、遮挡真实和接触物理仍分离 | 遮挡占据错误与不同外力条件下的配置保持 |
| 长期视频与事件逻辑 | PokéWorld 配对历史＋循环状态 | 程序状态监督、记录初始化与自由探索之间有距离 | 相同当前观察、不同历史的因果使用测试及监督成本曲线 |
| WAM／VLA 与高效控制 | FAR 冻结特征；AOPSI 增加自身状态数据 | 熟悉任务高分不说明未见任务泛化；组合成功仍低 | 固定前缀／算力／示范量，分开衡量表征、未来预测与数据覆盖 |
| 物理辨识与 real-to-sim | AP-SysID 显式小状态；Cléo 修改仿真 | 物性不可辨识、模型误差与策略错误可能相互补偿 | 留出激励与任务交叉验收，限制可修改模块以定位收益来源 |
| 人机／跨本体数据 | TouchHub、STIER 进入候选 | 几何／触觉对齐误差对最终动作的影响缺少统一度量 | 固定示范量比较动作、触觉、尺度误差对控制收益的贡献 |
| 视频与潜在动作表征 | StaDy 控制目标泄漏；CALI 关注计划排序 | 外观去泄漏、相机运动、控制相关性不是同一问题 | 终态相关动作与可控／不可控运动的联合干预 |
| Agent／自进化研发 | MFL 跨阶段交付；Ambient／S-Code 跟踪 | 单阶段进步不保证下游受益，记忆迁移可能越界 | 冻结 grader 的阶段交接、遗忘、作用域与总成本评价 |
| 人类科研流程 | Anthropic 随机试验增加项目启动 | 局部编码节省未跨过数据、设计、写作和完成瓶颈 | 以完成、独立质量与真实周期评估工具和工作流改造 |


后续跟踪：Onto官方工件、动态记忆更新与外部物理边界；ReGIC算法发布/遮挡占据/外力；PokéWorld全目录、ROM重建和自由游玩；FAR匹配前缀/I-O延迟/未见任务；AOPSI实际工件、特权辅助与完整链；Cléo总开发预算/真实统计/模块归因；AP-SysID算法包、留出激励和三次试验不确定性；StaDy完整语料/相机与控制语义；MFL冻结版本门槛/阶段交接/输入工件/独立验证；RCT长期完成/匿名分析包。Re-Aim、SpatialMem、TouchHub、STIER、CALI、Failure Diagnosis、Ambient Authority、S-Code、Beyond Pixels等进入候选，不将未展开解释为漏检。

## 2026-12-07 地图快照

窗口2026-12-04 09:00—2026-12-07 09:00（Asia/Shanghai），与12月6日成稿去重。最新arXiv公告仍4日；七篇重点均为3日UTC提交、4日公告的上期候选，本期首次详读，属于Selection展开，不冒充7日首发。八项重点：PlanSimArt、HeSIV、WAX、S²Mem、LoopEngine、Language to Co-Design、FireAnt、SenseNova-RoboRSI-9B。9B依据4日官方公告和实见工件入选，Hub创建11月30日／修改12月2日，不能改写权重首发日；此前两期遗漏属于Retrieval Failure。MiniMax M4官方notes实际3日，早于本窗，保留历史漏检，不挪日期。

持续地图保留 World Models／Dreamer、JEPA、DUSt3R／MASt3R／VGGT、PhysGaussian、Open X-Embodiment／DROID、DAgger、GRPO、Code-as-Policies 等经典参照。今日连接是：**结构与材料 → 可比较的运动语义 → 事件证据 → 可执行控制 → 冻结验收下的更新**。这是一张跨论文的问题地图，不意味着某个系统已贯通整条链。

| 问题分类 | 今日工作与趋势 | 未解决 gap | 可形成论文的机会 |
|---|---|---|---|
| 3D 资产与 generative simulation | PlanSimArt 结构计划指导几何 | 可导入资产、关节合理与真实接触是不同层级 | 结构／视觉提示冲突下，测关节、碰撞与交互误接收 |
| 物性与 real-to-sim | HeSIV 冻结先验＋逐粒子码 | 拟合轨迹不唯一，新激励下可能失效 | 有限观察下的辨识范围与主动选择激励 |
| 持久世界与 4D 视频 | 延续 WBench、Cosmos、Nostos；Rover 跟踪 | 保存地点、状态、接触和相机关系仍未统一 | 同一交互换视角／换时间后，状态与接触是否保持 |
| WAM 与人机／跨本体对齐 | WAX 共享末端、分阶段适配 | 相机坐标、指间接触与本体自由度仍有差异 | 固定预算下分离动作坐标、训练顺序与未来条件的贡献 |
| 视频表征与具身记忆 | S²Mem 保存、读出、依赖分开验证 | 可解码信息不一定支配动作；专家前缀范围有限 | 当前状态相同的历史干预与从零自主观察比较 |
| Robot Learning／RL | LoopEngine 用成功和失败逐轮更新 | 二值标签噪声、人工重置和跨任务回归未闭合 | 固定真实验收下，多轮收益、遗忘与交互总成本曲线 |
| 形态与控制自进化 | L2D 联合身体、规划和制造约束 | 控制搜索与形态贡献混杂，现实疲劳未建模 | 等控制预算下的设计收益与可靠性多目标评价 |
| LLM Agent 与执行接口 | FireAnt API／mock／端侧共同设计 | API 可达子集与原始 GUI 任务覆盖不同 | 接口粒度、后端偏差、schema 漂移对终态成功的影响 |
| 开放机器人 Agent | RoboRSI-9B 小规模权重与量化 | 局部坐标、基准分数和真机成功不能互替 | 相同 Harness、实例与预算下测量化及工具切换收益 |

近期趋势是把世界模型或 Agent 的“整体能力”拆成接口、数据、监督和执行的具体贡献。最缺的仍是**跨干预、跨环境而且能传到最终行为的证据**；更细的中间表征本身还不能填上这一 gap。


证据边界：PlanSimArt约20倍仅结构预测、端到端1.2倍，GT mask主表另有自动版，摩擦阻尼另设、同对象自碰撞禁用，代码权重未核。HeSIV 14条合成、每粒子8D，PAC0.199对0.210，CD跨表sum/mean不同，初速度变化碰撞CD0.224到1.057；13小时22分不含38K warm start，视觉重建和拟合另计，机构及工件未核。WAX 10K小时人类＋250小时机器人后另目标适配，RoboDojo28.22分／22.06%SR，Mind2Act900验证对4500测试不能严格排名，项目404。S²Mem96.3／85.3／80.9%，50对视觉干预92%换目标、86%两次完成，专家前缀后接管，有事件时间戳监督，代码coming soon，4090计时为warm快照。

LoopEngine LIBERO95.6→99.7、RoboTwin83.65→89.34、Franka48.2→72，真机人工二值检查和重置，FM比率代理、冻结backbone，Apache实代码及HF28.07GB包（参数12.44GB）可见。L2D15任务／12机器人／5类／2打印件，各6次真机试验，糖果96.2对1.5但洒5.2，踢高0.95对0.16但保护3/6对1/6、站立4/6对5/6，开环MPC、运行数天、代码soon。FireAnt4B OPD78→80.2、上下文p80 9248→4554，MobileWorld101/117为API可达子集，AppVerse专家成功过滤，真机演示非统计，完整工件未核。RoboRSI-9B 4日03:31UTC公告、27.97为seed0/layout0分数；374局部动作50mm内12.50→40.37%、误差155.8→68.1mm限可解析预测；18.82GB四分片、Q4 5.68GB加0.92GB projector，精确复现脚本待公开，不外推27B真机结果。

官方扫描覆盖命名frontier、中外高校及中国团队；PI429、TRI TLS、Princeton403、Meta旧索引和部分中文空壳保留检索缺口。Spatial-IQ7日是会议日期，首版7月／最新11月9日，非新首发；Cosmos／FantasticML已报道不重复。RoboLINE、Clay4D、PSM、Introspective Features、Toccata、SIP、DDMD-V等Selection跟踪；HexaShell4日Mind2Act适配为资源增量；Rover2日提交／3日公告，无窗口新证据。6376条分类记录／4913个唯一ID是跨日覆盖数，不是72小时新发数量。

后续追踪：PlanSim工件及真实接触；HeSIV机构／下载／新激励辨识；WAX项目／全测试集及本体消融；S²Mem工件／从零观察干预；LoopEngine标签噪声／总人工成本／回归；L2D工件／等控制预算／保护与可靠性；FireAnt全工件／后端偏差／真机统计；9B精确脚本／量化兼容／逐轮独立验收。本轮未训练、GPU推理、付费API或仿真真机复跑。阅读顺序PlanSimArt→HeSIV→S²Mem→WAX→LoopEngine，先做当前状态相同而历史不同的目标选择，和完整成功分开计分。

[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-12-07/)。

## 2026-12-06 地图快照

窗口2026-12-03 09:00—2026-12-06 09:00（Asia/Shanghai），与12月5日成稿去重。八项重点：WBench-Long、IPE、TinkerCube、Next-WAM、Decodable Not Transferable、Cosmos蒸馏技术更新、FantasticML、HarnessTax。最新arXiv公告仍4日；Cosmos依据4日官方技术更新而非旧模型首发，FantasticML依据5日BAIR官方发布而非2日论文首发。Next-WAM上期仅候选本期首次展开；WBench/IPE/TinkerCube/潜动作审计/HarnessTax为上一期候选未检到的Retrieval Failure回补。

持续地图保留 World Models／Dreamer、JEPA、DUSt3R／MASt3R／VGGT、Open X-Embodiment／DROID、DAgger／DART、Code-as-Policies、DGM 等经典参照。今日新增连接是：**物理与空间证据 → 可迁移表示 → 训练和推理分工 → 长程执行 → 独立于生成过程的验收**。这是跨工作的归纳，不代表某个系统已经贯通这条链。

| 问题分类 | 今日工作与近期趋势 | 未解决 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久世界与交互评价 | WBench-Long 扩展至小时；Cosmos 控制漂移 | 回到相似地点不等于保存状态，控制输入本身可供应世界信息 | 同一场景中分离地点、视角、对象身份和状态变化的长期验证 |
| 物理反演与 real-to-sim | IPE 前馈物性；HeSIV 逐粒子辨识进入候选 | 可辨识性、材料先验与校准仍相互影响，视频误差不是接触真值 | 在外观相同／交互不同的配对数据上测置信度与下游物理误差 |
| 空间理解与生成 | TinkerCube 联合语言、点图、相机和渲染 | 几何先验有误时，生成可能把错误“修饰”得更可信 | 受控几何扰动下的问答、重投影与生成三方一致性 |
| WAM／VLA 与 RL | Next-WAM 将未来预测放在训练端 | 辅助监督、在线想象和动作专家容量的贡献常混杂 | 固定动作路径与算力，检验未来监督是否改善 OOD 控制 |
| 视频表示与人机／跨本体对齐 | 潜动作审计；Clay4D 交互数据 | 控制标签、视觉后果与可迁移物理效果尚未分离 | 未见环境的效应对齐评价，加上相机／时间与接触负对照 |
| 高效世界模型 | Cosmos DMD、因果缓存与时间对齐 | 快速生成可能损失多样性、细节或动作质量 | 同一预算下联合测延迟、分布覆盖、状态保持和动作跟随 |
| 科研 Agent／自进化 | FantasticML 以研究问题评价改进 | 专家判断、验收隔离、环境开放度与总成本仍是瓶颈 | 跨任务保留收益、固定验收的连续改进与回归研究 |
| Agent 基础设施 | HarnessTax 分解提示、上下文、工具与委派 | 框架版本、模型能力和任务长度改变费用收益关系 | 等模型／等终态标准的组件因果实验与成本曲线 |

近期趋势是评价对象从单次输出扩展到整个过程。仍未解决的核心 gap 是：**哪些内部改善会稳定传递到可迁移、可验收的最终行为？** 一项好看的中间指标，不能独自回答这个问题。

证据边界：WBench正式840+校准L0 120分开；同地匹配不保证同视图/内容，移动箱子仍63.2%通过，Geometry人工一致59.48%。IPE密度r0.884，摩擦绝对误差不胜Astra；过度自信先验损害融合；代码与3.81GB专属权重可见但需大底座/约36GB外观权重，完整新数据待核。TinkerCube三阶段/1102万指令，系统工件未确认。Next-WAM动作看不到未来token，98.4/72.5%，8H100，真机五组各10次，代码权重待公开；168.29ms包括步数改变和执行优化。潜动作Ada71.1到40.8、Olaf74.5到41.3跨游戏，Workshop作者接收/代码配方可见，无原始游戏/潜变量再分发，非机器人结论。Cosmos4vs100是NFE，小时实验循环控制/描述且外部补充场景，未测多样性；Framework和模型OpenMDW1.1。Fantastic45/48至少一模型而非单模型；34.7不是成功率，专家共同构建非独立复现，全套约3000H100h/fallback需查。HarnessTax2.1x费用/无显著不等效/固定价格不含sandbox；HF卡11887runs/16.6GB，仓库及API404。

官方入口覆盖命名frontier/中外高校及中国团队，PI429/TRI TLS/Meta索引旧/智源腾讯百度空壳保留缺口；Princeton新域可读，上海根域可读。Anthropic HHH Robots仅月份，候选不冒充窗口新发；Gemini4Live2日17UTC/Freehand1日窗口外，Spatial-IQ7日未来不选。HeSIV、PlanSimArt、Clay4D、LoopEngine、RoboMo、S2Mem、SIP等已入池Selection未展开。四类arXiv6376分类记录/4913unique为跨批次覆盖，非72h新发。

下一轮：优先WBench状态变化/回访与缓存，IPE数据及方差校准/接触真值，Tinker工件/几何扰动，NextWAM工件/冻结路径对照，潜动作按键到物理效果跨域，Cosmos动作和多样性/缓存一致，Fantastic独立验收和任务成本，HarnessTax代码地址/全归档和当前版本。本轮未训练、GPU推理、仿真真机或付费API；建议WBench、IPE、NextWAM、FantasticML、Cosmos，先两场景状态回访反例。

[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-12-06/)。

## 2026-12-05 地图快照

窗口 2026-12-02 09:00—2026-12-05 09:00（Asia/Shanghai）。可核验去重基线为12月2日及此前成稿；12月3/4日无本地成稿，不补造。最新arXiv入口为12月4日公告。十项重点：Molmo 3、SimSure、RobotZero、Xiaomi-Robotics-U1、Nostos、WDDQ、Agentic Geometric Perception、Agentic Data Curation、MolmoWeb 2、Waiting for Gödel。U1以12月2日v2及代码/模型发布入选，首版12月1日不冒充新论文。BLIP-3D、Next-WAM、SIP、Praxis-1新技术报告、FrontierCS 2官方解读等已入池，Selection未展开。

持续地图保留经典 **World Models／Dreamer、JEPA、DUSt3R／MASt3R／VGGT、Open X-Embodiment／DROID、DAgger／DART、Code-as-Policies 与 DGM** 等参照。今日新增连接是：**空间监督 → 可复用记忆与资产 → 人机共享动作 → 学生／任务反馈 → 对改进过程本身的验收**。这是跨工作的研究地图，不能当作任何单个系统已经贯通的闭环。

| 问题分类 | 今日工作与近期趋势 | 未解决 gap | 可形成论文的机会 |
|---|---|---|---|
| 空间基础模型与表征 | Molmo 3 原生定位、几何与一般理解共训 | 3D 分数提升不稳定转化为控制；置信度与遮挡仍难校准 | 固定动作头与预算，分离几何监督、接口和数据来源的贡献 |
| 3D 生成与 real-to-sim | SimSure 行为规范；BLIP-3D 统一资产生成 | 视觉、碰撞、关节与真实物性仍不同步 | 生成资产的隐藏行为测试与跨引擎误接收研究 |
| 持久／交互世界 | Nostos 投影记忆；WDDQ 压缩与可预测性共设计 | 长时一致性、运动自由度、交互延迟存在权衡 | 固定路径幅度与总成本，测回访记忆如何影响行动自由度 |
| 人机／跨本体对齐 | RobotZero 共享身体法线和接触；U1 同步多相机 | 标定、遮挡、触力与动作标签保持难统一 | 区分表示对齐误差、预测误差和执行误差的干预基准 |
| WAM 与反馈学习 | SIP 用成功想象后训练；Next-WAM 多模态统一 | 想象更可执行是否以多样性／真实失败覆盖为代价 | 成功与失败共同保留的后训练及冻结动作专家对照 |
| Robot Learning 数据 | Agentic Data Curation 从学生失败反推示范 | 数据、训练配方、模型能力与试验预算混杂 | 等数据量／等步数下测可观测性、一致性与恢复覆盖 |
| Agent 工具与 RL | 几何程序搜索；MolmoWeb 2 经验学习 | 裁判偏差、工具验证、延迟与终态成功脱节 | 局部工具正确率到最终成功的误差传播及预算匹配 |
| 自进化与研究评价 | Waiting for Gödel；FrontierCS 2 研究代码任务 | 做题能力、编辑能力、迭代效率常被混写 | editor–target 交叉实验与完全隔离的最终验收 |


证据边界：Molmo3官方称开放代码而GitHub仍Code coming soon，权重树未读通，OFT的RoboTwinHard28.7vs16.3不泛化到不同动作头。SimSure论文104904与现卡85879+20808不同；只发布新增物理层，视觉源另取/部分gated；850单图生成仅117严格通过，规范不等于真实物性。RobotZero代码空/HF卡列LoRA+contacthead但文件树不可读；人类适配2H200约1.5天；18/20是视频/跟随组合指标，非闭环SR，结局样本先经VLM真实视频筛选。U1真机5/45→37/45每场景3次，ScanAR4.37s是单图不是多相机视频，移动任务物体不可直接沿用动作标签。Nostos0.115%reader不等于低成本，H10074.4GB/288帧347s/位移更短，代码comingsoon。WDDQ两阶段<16+24GH200h，8.81FPS/FVD63.4，VPT-IDM裁判且无DreamerV4匹配比较，代码/权重未确认。几何Agent每样本H10060min至3h，15/16优于最强方法但HAMMER退化，完整harness未核。数据Agent初始31.4→98，公开配方34.5是不同基线；训练配方一起变化/留出反馈最多3或5次；数字孪生由人先建，真机20/20和19/20；Agent活跃时间不含训练等待。MolmoWeb2代码真实可见，GRPO32GB30040h/裁判人工一致76%，46%对比旧Opus4.6不能代表全前沿；轨迹62K与新数据约34K口径分开。Waiting固定权重/5模型3基准，编辑优势不稳定不证明RSI不可能，完整工件未确认。

后续追踪：Molmo3训练实现/11数据与动作头消融；SimSure版本清单、隐藏行为规范、跨引擎与真实物性；RobotZero加载代码/未筛选结局与接触鲁棒性；U1多视角时序与标签；Nostos位移匹配/延迟和主体冻结；WDDQ工件与总成本；几何Agent预算匹配/验证错误；数据Agent固定配方与全成本；MolmoWeb2裁判和终态；Waiting editor-target跨任务交叉验证。保留JEPA、视频表征、RL、数据对齐经典分支。PI/TRI/Princeton/上海AI Lab部分入口失败，智源无正文、Meta索引旧、HF树不可读，均为Retrieval Failure边界而非Selection。

本轮没有训练、GPU推理、付费API、仿真或真机复跑。建议Molmo3→SimSure→RobotZero→Agentic Data Curation→Waiting，先做15件小资产隐藏行为条件验证。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-12-05/)。


## 2026-12-02 地图快照

窗口 2026-11-29 09:00—2026-12-02 09:00（Asia/Shanghai），与12月1日成稿去重。arXiv最新12月1日公告，本文新论文主要11月30日UTC提交。十项重点：WorldOlympiad 2.0、Scaffold3D、LoopCA、Harness²、Terrain-Grounded Imagination、AIRoA MoMa、EnvOpt、Semantic Forcing、NVIDIA导航扩展、Skild/OpenShell。WorldOlympiad以2.0新版本入选；AIRoA以新平台论文入选，数据首发时间不推断。RoMA、RecWM、Zetta-RSR、ReCal-VLA、RoboVerify等已入池，Selection未展开；DeepMind文献工具12月1日官方新增进入基础设施跟踪。未把旧GR00T2、汽车Alpamayo权重和未来机器人分支混为一次现成开源。

今天的连接是：**几何锚点 → 相机与动作共同坐标 → 可学习／可精算的世界分工 → 原生执行与连续验收 → 工具和环境更新**。这是一张跨工作的问题地图，不代表任何单个系统已经完成整条闭环。经典 World Models／Dreamer、DUSt3R／MASt3R／VGGT、Code-as-Policies／VoxPoser 和 Open X-Embodiment／DROID 继续作为参照；JEPA 与潜变量表示分支保留，不因今日缺少入选新作而删除。

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 空间重建与 real-to-sim | Scaffold3D 用 SfM 锚定学习几何 | 错误锚点、尺度与可见面仍不能保证可执行资产 | 几何来源置信度到碰撞／接触误差的传播评测 |
| 4D 世界与动作条件 | LoopCA 统一射线和动作场；RecWM 在候选池探索互相修订 | 已知轨迹预测与自主动作选择之间仍有距离 | 固定数据下比较坐标对齐、联合预测与闭环控制的独立收益 |
| 模型式 RL 与仿真 | TGI 计算地形、学习响应；ReCal 校准混合 | 预测误差、梯度可靠性和部署跌倒不必同步 | 已知几何误差与动力学误差分离的预算—风险曲线 |
| 世界模型评价 | WorldOlympiad 2.0 比较连续路径和速度 | 轨迹恢复、裁判、本体与 native protocol 仍混杂 | 同轨迹多渲染／多帧率／多本体的指标不变性测试 |
| 数据与人机／本体对齐 | AIRoA 保留步骤链与采集来源；NVIDIA 推进跨运动域 | 成功片段选择、内部训练集和本体接口限制复验 | 相同小时数下比较完整链、成功碎片和恢复片段的学习效用 |
| Agent 与可训练工具 | Harness² 诊断后训练定位器与技能；RoMA 探索环境规模 | 工具分工、训练预算和仿真建模贡献难拆开 | probe 诊断正确率、工具选择后悔值与留出任务迁移 |
| 环境与自进化 | EnvOpt 让训练反馈改变环境；Zetta 连接真实纠正 | 验收器会错，长期成本和未知失败仍未闭合 | 冻结外部验收的多轮环境演化，测能力增长与回归 |
| 视频表征与事件状态 | Semantic Forcing 从外观记忆转向事件推进 | 语义流畅、画面正确与物理可行仍不等价 | 事件状态真值与视频／语言裁判的交叉因果审计 |
| Agent 执行基础设施 | Skild 将沙箱与独立硬件服务连接 | 权限正确不保证允许动作的任务级安全 | 同能力、同权限下测危险但合法的动作组合与恢复 |

关键边界：WorldOlympiad1100参考/各模型500/2500rollouts，300新真机示范另计；单臂与共享双臂不可混排名，分数非成功率，v2分支内容本轮不可读。Scaffold3D任意尺度/512×384，错误SfM可污染，HF文件树未读通。LoopCA可见面/供给动作，留出episode非留出任务，四视角增强18.8→80.6非通用真机；2循环5.32s/4循环7.16s。Harness²八题69vs各题此前最佳38.5，真机23/30，小样本/已知CAD，直接VLM真机速度比为估算，7.1h版本一次人工介入。TGI已知地形查询非完整世界学习，同迭代加速而非同成功最优，PPO默认/跌倒更多；快速脚本success是距离比例，论文是无跌倒且距离≥70%。MoMa原始80k/公开5025/内部训练15952小时三套，公开完整链2.6%，60/70是PA级，directFT预算不同，专用数据条款/权重树未读通。EnvOpt4B22.08→38.30私有测试，960vs3000任务非总成本匹配，30B AppWorld不胜FixedEnv，MIT代码/权重待发布。SemanticForcing32A800，7B规划器另计，324组45秒，VLM语义指标/主表promptrewriter不同，项目页不可读。NVIDIA机器人变体本周计划、汽车版11月10日旧权重、GR00T2earlyaccesssoon；新路由没有统一性能表。Skild官方demo无完整成功/长期统计，权限不等于物理任务安全。

下一轮：跟踪WorldOlympiad v2和索引/原生协议，Scaffold权重许可/尺度和离群点，LoopCA完整代码/条件噪声/未见任务，Harness构建工件与训练总成本，TGI完整协议/质量摩擦shift，AIRoA转换freshness和完整链/内部数据差异，EnvOpt检查点/冻结验收/长程回归，Semantic事件真值与独立裁判，NVIDIA机器人分支与路由配方实际开放，Skild应用和任务级约束。候选RoMA环境verifier/真实泛化、RecWM等预算重遮蔽、Zetta实际人时与等效小时、ReCal梯度校准/rollout比例分离。TRI403、BAAI无正文、若干项目/HF树不可读，保留Retrieval Failure边界。

本轮性能均作者/官方，没有训练、GPU推理、付费API、仿真或真机重跑、大资源下载。建议WorldOlympiad→Scaffold3D→LoopCA→Harness²→EnvOpt，先做20条解析轨迹的变速/停顿/反向/帧率审计。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-12-02/)。

## 2026-12-01 地图快照

窗口 2026-11-28 09:00—2026-12-01 09:00（Asia/Shanghai）。去重基线为28日成稿；29/30日无可核验成稿，保留空缺。arXiv最新30日公告，论文多26/27日提交；不得将公告或媒体时间冒充首发。重点十一项：InstanceRecon、TESLA、MemoRenderer、CogACT2、单层VLA在线RL、RALLY、MultiVerse、MemRSI、NVIDIA AutoFA、Mistral Clipstral、Bench the Weights。AutoFA/Clipstral为30日官方新增；CogACT2 26日工件是此前Retrieval Failure回补。EponaX/ELITE/AIChipBench等已检索，按日期与展开优先级做Selection。Hy3D30日英文新闻不覆盖25日API原日期。

持续地图继续保留世界模型、JEPA/RSSM、视觉表征、人机/跨本体对齐、RL 和 Agent 等分支。今日新增连接是：**对象与表面身份 → 几何/动作对齐 → 反馈适配 → 来源和状态验收**。这是跨工作归纳，不代表某个系统已经贯通整条链。

| 问题分类 | 今日映射与趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 可操作空间与生成仿真 | InstanceRecon 的分离对象；TESLA 的原生动态表示 | 完整几何、可分离与真实接触/力学仍分开验收 | 同一对象在重建、编辑、碰撞、动作回放中的误差传播 |
| 持久世界与视觉记忆 | MemoRenderer 用表面对应索引历史 | 外观自洽可能保留错误；真实几何与 ID 有噪声 | 错误记忆持续时间、状态变化后正确遗忘的因果评测 |
| 人机/跨本体与监督 | CogACT2 相机空间、ImageAct、人类运动补充 | 几何伪动作不含接触成功，标定错误易混进学习 | 固定数据量，分离坐标统一、静态监督和真实交互的收益 |
| 在线 RL 与程序课程 | 单层 VLA；RALLY 读取代码选练习 | 辅助模块、预算、环境覆盖与策略容量相互混杂 | 相同环境步数/总成本下的容量—课程联合消融 |
| Agent 与记忆自进化 | MemRSI 训练后接纳修订；Bench the Weights 多缺陷修复 | 开发集适应、延迟收益和真实故障分布尚不足 | 独立验收下保留中间修复，测后续学习而非当前评分 |
| 视频表征与数据工程 | Clipstral 联合图文视频检索 | 语义相似、时序理解、物理相关和策略价值不等价 | 时间反转/细粒度动作难例检索及实际下游收益 |
| 可验证基础设施 | MultiVerse 状态与过程检查；AutoFA 失败探针 | 验收器自身会错，失效模式未完成干预因果证明 | 评分器交叉审计，加定向修复的留出回归验证 |


关键边界：InstanceRecon真实扫描只验证可见面，N与注意力开销非恒定；TESLA对象级动画非动作物理，FVD778.43/9.2s不等于最快，数据准备50kGPUh。MemoRenderer M.PSNR22.7539vs无检索19.9162为同次生成历史自洽、各策略独立训练，代码pending。CogACT2 2.4B/32B200六天；RoboTwin74.0clean到random与95.3mixed分开，RoboDojo26.53SR/32.24Score不是全领先；代码可读、HF入口可见但文件未读通，预训练/微调/ImageAct待开放。单层RL还更新editpolicy/critic，真机HITL，完整系统与VLA-alone分开。RALLY11.7到62.8跨任务，92.5真机小设置；代码包未确认。MultiVerse35服务809工具/71280计分尝试，结果和行为两类验收；环境本轮未下载。MemRSI77.5与+8.6为judge，反复验证门槛是开发信号，不是永久留出。AutoFA31vs1Good模式、pooled几何均分均0.75，因果干预仍路线图。Clipstral1.24B/1024维/16帧，最佳分辨率表格不等于统一预算，训练全数据未确认。Bench权重80%是损失恢复；1日注入流程计划未确认落地、8日完整42题未到期。

下一轮：跟踪InstanceRecon/TESLA可运行文件及真实接触验收，MemoRenderer发布包/坐标和ID噪声，CogACT2基础模型和ImageAct，单层RL总预算/独立策略，RALLY读代码与随机/轨迹配平，MultiVerse环境清单/评分器审计，MemRSI代码/同预算继续训练/新人物留出，AutoFA定向修复回归，Clipstral文件与时序难例，BenchTheWeights注入器和8日数据。TRI403/BAAI壳/AIR及部分HF文件树不可读，保留检索边界。

本轮所有性能均作者/官方，无训练、GPU推理、付费API、仿真或真机重跑、全量大资源下载。建议InstanceRecon→CogACT2→MemoRenderer→单层RL→MultiVerse，先做10场景的搬动/换色/身份交换检查。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-12-01/)。

## 2026-11-28 地图快照

窗口 2026-11-25 09:00—2026-11-28 09:00（Asia/Shanghai）。与27日去重；arXiv四类及RO新稿页仍为26日公告，多数论文25日UTC提交。展开十一项：LingBot-Map 2.0/Navi、ActRosetta、RoboRSI-27B新文章/脚本/GGUF、Dianjing、AgenTAP/EgoTAP-4D、Agentic LongLive、DynMF2、EvoLink-Bench、Maco-RL、HF Swarms、HY-3D-3.6 API。LingBot、HF及RoboRSI26日指引是此前Retrieval Failure；ActRosetta/Dianjing/DynMF2已在池中，本期展开属Selection调整。

持续地图保留历史；今天新增的是“记忆、接口、学习”的可验收连接。下表中的机会是基于公开证据的研究推断，不是已被这些工作证明的结论。

| 问题分类 | 当天证据与近期趋势 | 未解决 gap | 可形成论文的机会 |
| --- | --- | --- | --- |
| 持久空间、重建与导航 | LingBot 把历史修正写回上下文，并测下游导航；DynMF2 用结构化运动约束单目 4D | 完整 GCR 未公开；辅助探索、尺度漂移、运动分解与实际任务效果分离 | 固定导航器，对地图修正、记忆时效和重定位做受控干预，测收益是否持续 |
| 动作条件世界模型 | ActRosetta 检查接口，Dianjing 检查强先验的最小动作适配 | 视觉提升可能来自编码修复，仍不保证物体状态与闭环控制正确 | 把接口正确性、动作敏感性、状态准确性、决策收益作为四项独立验收 |
| 视频表征与人类数据 | AgenTAP 用视觉推理补遮挡后对应，再教专用追踪器；Motubrain 暴露跨源对齐需求 | 高成本标注、错误深度、数据许可与下游回归 | 只对不确定轨迹调用 Agent，用成本受控的主动标注证明净收益 |
| 长视频与世界记忆 | LongLive 将实体记忆异步送入生成器 | 单向记忆不核实执行，真实总成本高，旧状态可能被重新注入 | 设计带验证与版本号的记忆提交，测一致性、纠错、等待和 GPU 总成本 |
| Agent 与机器人自进化 | RoboRSI 协同模型/工具；EvoLink 区分保留、更新、恢复；Maco 以混合 RL 扩域 | 教师贡献、环境泄漏、更新是否真被使用、旧能力回归 | 同任务同预算拆开模型更新、工具更新与记忆更新，跨任务延迟验收 |
| 通信、协作与基础设施 | HF 小共享模型能学会通信，配额调度使多域训练更稳定 | 私有信息任务不能证明通用协作缩放，推理/训练账本不统一 | 在单 Agent 可解与不可解两类任务分别给预算曲线、消息价值和故障恢复 |
| 生成式 3D 资产与仿真入口 | HY-3D-3.6 发布可控导出、几何/纹理接口 | 产品规格、资产几何与接触物理之间没有自动保证 | 固定输入与后处理，测几何、重光照、碰撞和下游任务可用性 |

经典参照继续保留：SLAM 的回环与位姿图解释“输出修正/内部记忆修正”的区别；Dreamer、RSSM 与 JEPA 提醒我们预测表征应服务决策；Diffusion Policy、Code as Policies、CTDE/多智能体 RL 提供动作与协作基线。今天没有把它们重新包装成窗口内新工作。

证据边界：LingBotMap基础公开权重4.63GB、无GCR；GCR VBR4.72m对新版在线17.01m，旧版31.12m。Navi68.6%有模拟器几何和路径执行，重建几何完整GOAT40.76%/自建26.28%，均先模拟器辅助探索；数据manual-gated，模型16.13GB Apache。ActRosetta42%为预测误差，默认NWM规划另路径未受同错误影响、控制收益未证；封存测试是作者内部Agent生成，无第三方复验。RoboRSI26脚本/27文章新，主模型旧23日，54.71GB主权重与16.74GBQ4+0.93GB投影器可列；34.7新协议均分不混旧57.1，真机6/10与9/10，VLA仍用跨任务真实示范，RL是未来方向。Dianjing33B冻结/114M适配/65h/32H20/8epoch，WorldOracle四轨最高非成功率，代码权重未确认。AgenTAP297.2h总源视频非全量VLM核验，141-184K输入tokens/query，D4RT均值改善但DexYCB定位回归；TrackingBench图像/评测脚本可列，EgoTAP全包/代码待确认。LongLive0.9%时间开销非算力，H10015.9FPS，B200六GPU34.3FPS，RLplannercomingsoon。DynMF2硬运动分配、EM无渲染不等于整个重建无渲染，深度/轨迹瓶颈，代码未确认。EvoLink19635是评分槽位/不同cohort/部分无learner/非统一预算，代码MIT、任务包需另取，smoke非学习证据。Maco64训练+32-40推理设备；最佳均值68.41vs64.28和12572vs13091GPUh非普适便宜，评分泄漏修复是关键。HF博客75步32留出81.25%与代码50步192留出60.9%两次运行分开；后者2.38GB权重可列，小任务通信前提不证明通用协作缩放。

遗漏兜底回补：Motubrain2官方正文24日/列表25日与26-27报道分开，按最早24日不计今日72hTop；20B四流/Canonical55/有效掩码/人类UMI机器人对齐与冻结模型HarnessRSI纳入长期分支；3137episode总运行不是32次seen指令消融，7/32WAM、25/32Harness无WAM、29/32完整，代码权重按钮comingnextweek。WALL-OSS1官方23日不把25-27媒体当首发；原生VLA/312任务/XRHarness待专题。XiaomiWorldModel2原论文1日，27报道未证新技术版本或工件，不刷新旧结果日期。Hy3D3.6进一步查得25日更新的专属官方调用指南与模型列表，已从候选转入第11项，训练架构/盲测未核实，资产外观与物理可用性分别判断。

下一轮：GCR权重/源码与导航同条件；Map许可和Navi数据包；ActRosetta工件/接口到控制；RoboRSI量化/跨任务留出/总成本；Dianjing代码LoRA与高噪声消融；AgenTAP发布包/标注成本/跨数据回归；LongLiveRLplanner与总GPU秒；DynMF2代码/非刚性；EvoLink适配器实际更新与同cohort；Maco发布工件/队列和环境泄漏；HF两次实验的checkpoint版本及同预算任务；Motubrain真实可运行开放、WALLOSS原报告、Hy3D专属官方页、Xiaomi新发布证据。官方入口PI429/CMUTLS/Princeton403/AIRTLS/BAAI壳保留检索不完整边界。

所有实验数值作者/官方，本轮无训练、GPU推理、付费API、仿真/真机、全量大权重数据下载。建议LingBot→ActRosetta→AgenTAP→Dianjing→EvoLink，先20条动作接口与时间对齐。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-28/)。

## 2026-11-27 地图快照

窗口 2026-11-24 09:00—2026-11-27 09:00（Asia/Shanghai）；与 26 日成稿去重，最新可读 arXiv 公告为 26 日，多数论文 25 日 UTC 提交。新增十三项：ABot-World 0.5、WorldExpand、WorldInteract、PhysReader、Cairn、WorldReforge、X-Harness、RoboEvo²、ShowNow、PROVE、Tripo H3.5、Meta AgentBox、Cogentic 新论文集。ABot、AgentBox、Cogentic 与 Tripo 为此前漏检回补，保留原日期；不把旧方法论文和晚到转载当首发。

| 问题分类 | 今日映射与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久空间与三维资产 | WorldExpand 联合稀疏视图；Tripo 将几何接入制造验收 | 生成补全、几何真值、可打印性和可交互物理仍脱节 | 固定视点预算，测覆盖、几何、拓扑与任务可用性的一致性 |
| 材料与可组合物理 | WorldInteract 速度增量接口；PhysReader 仿真—现实输入反转 | VLM 估参、有效材料与真实接触响应没有共同置信度 | 参数可辨识性×跨材质留出×接触事件误差的系统评测 |
| 视频世界与连续因果链 | ABot 数据/事件对齐；ShowNow 预备动作分支 | 物理正确、响应及时、长期状态保持和计算开销缺少同一协议 | 同权重、同动作序列下的响应—一致性—成本曲线 |
| 3D 运动与 VLA | Cairn 用对象 SE(3) 先验引导冻结策略 | 成功抓取后的搬运收益与全 episode 泛化容易混用 | 按抓取、路线、姿态、碰撞拆解闭环收益及适用条件 |
| 数据与表征 | WorldReforge 失败接触/成功保持；PhysReader 测量一致性 | 局部物理对应更好是否真的改善策略仍缺证据 | 固定数据量的成功/失败配比及预测—控制双重验收 |
| Agent 与策略自进化 | X-Harness 条件化设计；RoboEvo² 修复内化 | 增益来自更多搜索、工具、训练还是记忆，且回归/成本易漏报 | 冻结预算与外部测试，分离发现、蒸馏、再发现的边际收益 |
| 验收与科研基础设施 | PROVE 证据奖励；AgentBox 隔离；Cogentic 证明账本 | 外部证据到达、访问边界、结论真实性尚未贯通 | 可重放的证据链；测正确但无证据、证据齐但结论错的分离 |

持续地图保留此前 JEPA/RSSM、4D 表征、人类视频、人机/跨本体对齐、强化学习和主动感知分支。本期增加的连接是：**输入测量一致性 → 可组合状态接口 → 有反馈的执行 → 外部证据验收**。这是从多篇公开工作的共同问题归纳，不代表任一论文已经完成这条闭环。

关键边界：ABot Iris21FPS与Halo音视频分开，8.26倍仅decoder，v0.5报告待发布；WorldExpand定量使用真值源深度，8.6倍仅四方向去噪，端到端未完整计时；WorldInteract90%是画面目标开始运动，物理控制器为无摩擦中心碰撞，未核验资源公开。PhysReader16物体80掉落，有效材料非固有常数，0.677vs0.745差异区间含零且总回放损失不全面占优；GitHub只有展示，HF401。Cairn95.1%自建集，第三方位置轴全episode38%，正确抓取适用子集81.1%；资源将公开。WorldReforge30.35GB模型可列出，eval仍uploading，训练代码/数据不含。X-Harness489380rollouts，VLABench+42.8点，标准LIBERO退1.1点，代码地址404。RoboEvo²13.41GB主策略auto-gated，逐轮API下降非总成本，EWC保留旧能力，需自接模型客户端。ShowNow620→208ms含不同训练配置，预计算同权重主要减少空tick；不含网络/显示硬件且画质下降。PROVE一协议/十留出序列，adapter未确认。Tripo无技术报告/独立几何评价；AgentBoxunderconstruction无独立隔离审计；Cogentic25日六篇材料的Lean工件尚未公开，旧专家核验不等于新结论已确认。

下一轮：ABot完整报告/因果链数据与事件回归；WorldExpand预测深度/覆盖预算与完整耗时；WorldInteract接触/旋转/摩擦和可运行工件；PhysReader有效材料参考与输入跨域验证；Cairn误抓/多物体/时延；WorldReforge完整manifest与预测到控制；X-Harness仓库/新旧任务与总成本；RoboEvo²两轮预算配平/修复内化/长期回归；ShowNow同权重端到端响应；PROVE跨协议/外部证据通道；Tripo修复前后几何；AgentBox合成标记隔离；CogenticLean代码及theorem核对。DynMF2、NeurCo、ActRosetta、Force探针、CoTacWAM、CoWM、WorldBridge、DemoFoundry、Loop4D、SEEK、OS-Memory与Real2SimLab已检索未展开，属于Selection。所有性能均作者/官方；本轮没有模型训练、GPU推理、仿真/真机评测或证明复查。

建议阅读WorldExpand→WorldInteract→PhysReader→X-Harness→RoboEvo²；首项验证为20段轨迹的条件、动作与事件时间检查。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-27/)。

## 2026-11-26 地图快照

窗口为 2026-11-23 09:00—2026-11-26 09:00（北京时间），与25日及此前成稿去重。重点十一项：MoGe-4D、OmniAct、iWAM、SimPWM、Exploratory Midtraining / β-Data、RFW-W、ROAM-Bench、OmniHarness-RSI、MAGI-2、NWM3.0、DeepMind Mass Spec Skills。论文多数24日UTC提交、25日公告。MAGI-2与SenseNova U1.6更早材料明确Retrieval Failure回补；WorldFoundry25日活动不改7日论文首发日期，不混同另一PyPI项目。

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 统一 3D/4D 空间表示 | MoGe-4D 统一几何、运动与查询 | 好几何、长时身份和控制收益未共同验收 | 双坐标一致性×遮挡×动作任务的分层基准 |
| 世界知识到动作 | iWAM 保留未来条件；NWM 双闭环 | 未来信息被利用、监督对齐和时延贡献混杂 | 同骨干、同动作步数的条件干预与成功—延迟曲线 |
| 跨本体与人机对齐 | OmniAct 输入场景运动学；β-Data 增加恢复路线 | 形态条件、总数据量和采集人时未充分分离 | 固定数据预算的图交换×恢复数据因子实验 |
| Real-to-sim 与生成模拟 | SimPWM 输出状态与视频；RFW-W 扩资产源 | 模型能忽略状态；估计物理不等于测量真值 | 冻结/错位状态干预，连接资产接触误差与下游失败 |
| 主动空间智能评测 | ROAM 分开结果、必要证据与强佐证 | 证据不足与拿到证据仍推理错误并存 | 信息补全×几何输入×评估器校准的独立消融 |
| 多模态 Agent 自进化 | OmniHarness 改工作流；Mass Spec 封装工具 | 推理、工具质量、选择噪声与完整成本难归因 | 冻结外部测试，测净救回、回归、证据精度及总成本 |
| 视频规模与后训练 | MAGI-2 扩稀疏计算与数据 | 偏好提升可能掩盖规则能力退化 | 同样本同预算的审美—规则—时序三维回归审计 |

持续地图的本轮变化是：空间、形态、未来条件、仿真状态和恢复经验都开始成为可单独干预的研究变量。**研究机会在于证明模块连接处的因果贡献**：有坐标是否真的影响动作、有状态是否真的控制画面、有工具是否真的改善证据、有更多经历是否真的带来留出任务收益。这些机会是基于今日资料的研究推断，尚未验证。


证据边界：MoGe代码/数据coming soon，64A100-40GB/160k步；50帧全对查询对4RC约4倍，OpenD4RT比较含假设，500帧相机轨迹不等于密集动态可靠。OmniAct约80万本体有成功训练轨迹，400M策略；真机14/20与13/20，Code/Data soon。iWAM85%真机各任务20次，6倍时延图的基线成功率8步、计时2步；项目404。SimPWM源码可见，H3-C权重API401；冻结刚体H3-C举起42→10、LTX57→49；非控制成功率。β-Data记录时长匹配不等总人时；代码soon。RFW-W1010386资产记录/2228数据集类别条目非去重语义类；71.2/41.8为仿真，49刚体未完成导出；公开复现范围完整任务仍blocked/not_run，全库未核验。ROAM manifest250/27、约17.1GB场景归档可见，未启动；T=A∧N，脚本演示不算VLM轨迹。OmniHarness test+8.86/+8.13/+6.23，部分工具调用增加，未核验代码/总演化成本。MAGI旗舰报告/工件待发布，官方能力回归是假设。NWM54%整车时延、36倍仅attention，官方无完整协议。MassSpec约97%仅100库内化合物×3，排除暂时基础设施错误，不是未知分子发现。所有结果作者/官方，本轮未训练、调用付费模型、下载大权重或运行模拟器/真机。

下一轮：MoGe/OmniAct/iWAM工件，SimPWM权重/状态干预，RFW全量manifest/动态任务，ROAM隔离与重置，β-Data人时/恢复回归，OmniHarness轨迹与教师成本，MAGI后训练回归，NWM完整时延协议，MassSpec库外弃答。Any2Act、CriticJEPA、CIA、RoboProbe、Physicl Scenes、SpatialCraft、SofaSpace、FactorWorld和DexWAC已检索未展开，属于Selection；Physis/REAL保持新版一手材料待核验。

阅读MoGe→OmniAct→iWAM→SimPWM→β-Data。第一项实验：20段状态冻结/错位审计，分别测状态、画面跟随与接触违规。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-26/)。

## 2026-11-25 地图快照

窗口为 2026-11-22 09:00—2026-11-25 09:00（北京时间），与24日成稿去重。主要新增：Lyris、WorldLatent、Native LAM / PAWlicy、Real2Worlds2Real、RoboUniverse-10K、RUIBench、SWEEP-Bench、Innata-0、HumanCOIN回补、WorldGPT、ShellBench、Siren、ComputeWise。多数论文23日UTC提交、24日公告；HumanCOIN19日论文/更早工件与24日活动分开，明确此前Retrieval Failure。

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久空间与 3D/4D 生成 | Lyris 补未见布局；WorldLatent 统一感知/生成 | 重访一致、绝对几何与物理可执行仍分离 | 布局—记忆—几何三路干预，测编辑传播与错误写回 |
| 世界知识到动作 | Native LAM 压缩动态；WorldGPT 跨本体共享 | latent 跟随与控制净收益、跨本体负迁移仍缺统一实验 | 时间反事实加真实动作干预，比较不生成视频的策略 |
| Real-to-sim 与仿真训练 | Real2Worlds2Real 闭环修订；RoboUniverse 扩可执行环境 | 参数可识别、环境真实性与 verifier 正确性未被规模保证 | 固定观测构建 twin，以留出刺激、重置和漏洞审计验收 |
| 动态操控与接口 | SWEEP 按速度配对；RUIBench 控制动作表达 | 历史帧是否被用、决策压缩是否丢反馈 | 速度×时延×接口，分解感知、控制和完成判断 |
| 人机与跨模态对齐 | HumanCOIN 分层记录意图代理 | 代理信号增量价值与跨人泛化尚未证明 | 前瞻窗口、错位代理、跨人留出的信息增益实验 |
| 系统恢复与持续学习 | Innata 共设计 WAM/Agent；技能回流训练 | 救回失败与破坏已有成功、每轮进步未充分隔离 | 固定模型逐层加恢复，冻结留出集并报告回归 |
| 通用 Agent 与研究效率 | ShellBench 验收完整性；Siren 测边界；ComputeWise 测答案成本 | judge 噪声、同集调优、选择偏差和总成本 | 未见工作区×重复运行×外部验收×支持结论成本 |

连续地图的变化是：**表示、环境、动作接口和验收器不再只是模型周边的工程细节，而成为可以独立提出假设和实验的研究对象。** 但把它们组合起来仍需证明收益归因：空间更稳定是否改善控制、工具更强是否偷换任务、Agent 更积极是否越过边界、更多 GPU 工作是否提供新证据。以上机会是基于今日资料的研究推断，尚未验证。

工件与指标边界：Lyris单H100往返约28分钟生成加10分钟规划，未实时；WorldLatent的1.3B融合消融与14B主结果分开，尺度偏移对齐不是绝对尺度。Native LAM仓库目前是网页，未见训练Python；PAWlicy93.6%是随机化训练协议，部署106ms接近不生成视频Fast-WAM103ms。Real2Worlds2Real每真机任务30次，28.1M→13.9M只测构建token，完整系统工件未核验。RoboUniverse实际目录10807行/留出500行，场景未启动；85.8%为仿真，SFT0.8→21.2%固定ClaudeCode；约1500H100小时。RUI实见12LoRA/约6.23GB和轨迹，程序真机36%对逐动作42%，失败误报82.1/70.9%的分母是失败episode。SWEEP真机720次为含接触半分的score，速度区间也不同。Innata代码待发布；RoboDojo成功15.98→24.17与复合Score30.02不可混用。HumanCOIN10k/2k/500h分层，代理非真值，多数gated，全量未核验且无策略收益证明。WorldGPT24日新闻，12项排名截至12日，技术报告待发布。ShellBench评分噪声与全条件验收；Siren同集调优离线回放不能外推部署；ComputeWise九任务筛选/同集调优且无真实GPU上完整Agent实验。所有headline均作者/官方，本轮仅资料与工件清单核查。

下一轮追踪：Lyris/WorldLatent代码权重与几何/长时/交互验收；NativeLAM训练开放及latent干预；Real2Worlds2Real可执行工具与留出物理刺激；RoboUniverse抽样重置/隔离/verifier；RUI同权重真机反馈；SWEEP历史与延迟交互；Innata恢复回归和skill逐轮净收益；HumanCOIN获准小样本/跨人前瞻；WorldGPT技术报告及跨本体消融；ShellBench冻结包/重复judge；Siren留出场景；ComputeWise真实短作业验证。Physis-v1-Preview、REAL榜单/Olympics已入候选但一手细节不足，保持发布待核验；WorldFoundry25日10:30晚于截止。EgoStudy/ReWeave/ACAP/VITA-WAM/Spatial-Zero/VeriWorld/Self-Upgrading已检索未展开，属于Selection。

建议阅读Lyris→WorldLatent→NativeLAM→RUIBench→ShellBench。第一项验证：固定输入latent交换/置零，或同模型同预算接口/反馈对照。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-25/)。

## 2026-11-24 地图快照

窗口为 2026-11-21 09:00—2026-11-24 09:00（北京时间），与 23 日成稿去重。已读到 23 日 arXiv 公告批次，多数新论文 20 日提交；公告、提交与资产日期分开。新增十一项：NoPeWorld、Zing-1.0、StereoVLM、场景几何审计、Ego4Gen、LS-MBPO、Round-Trip Check、RoboTrack、RoboCap-10k 技术报告、CoEvoBench、DeepMind 形式验证量子 Agent 官方发布。NoPeWorld 21 日工件公告和 COLMAP LoMa 镜像此前漏检，按 Retrieval Failure 回补；RoboCap 数据较早已有预告，DeepMind 论文 6 日首发，均不冒称本期新论文/数据首发。

| 问题分类 | 今日映射与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久世界与规则 | NoPeWorld 约束命令；Zing 由引擎维护状态 | 状态、意图、渲染和交互性缺少共同验收 | 状态事件日志与画面事件配对，测违规及误停 |
| 度量空间与 real-to-sim | StereoVLM 使用双目标定；激光扫描审计 Agent 场景 | 输入证据错误与未利用已有证据混杂 | 尺度/标定干预×误差报告×留出房间 |
| 4D 表征与动作 | Ego4Gen 从几何/运动 latent 映射控制 | oracle 未来、可解码性与实际预测闭环未完全分离 | 固定任务交换/打乱 latent，测控制因果贡献 |
| 规划与模型式 RL | Round-Trip 检查搜索漏洞；LS-MBPO 缩短想象链 | 搜索更多与预测更长都可能积累失败 | 搜索预算×rollout 长度，报告成功/回归和总计算 |
| 数据与人机对齐 | RoboTrack 调整运动点分布；RoboCap 统一度量标签 | 跟踪和标签精度是否改善策略尚缺等预算证据 | 分层注入接触/尺度/遮挡噪声，测下游动作收益 |
| Agent 与科研演化 | CoEvoBench 联动模型/harness；Lean 外部验收搜索 | 首轮收益难转持续改进，弱 verifier 易自证 | 冻结外部测试，联合测每轮新增成功、回归及总成本 |

工件与指标边界：NoPeWorld 已见11个预测头和归档，Collision 的74%→16%不能配上 Prediction 的约1%开销；完整系统需上游大模型及80—96GB显存。Zing 23.82FPS 为H200加两张H100的短序列吞吐，长交互首帧10.33秒；系统代码/权重未核验公开。Stereo 8B深度与2B控制分开；控制38.1%→42.4%来自仿真。场景审计仓库主要单房演示，HF仅占位，评测代码待发布；误差报告在同30房设计测试。Ego4Gen混合视频适配后Hard15.2%→26.4%，Easy46.6%→37.2%，专家未来latent实验另列。LS-MBPO跨硬件计时不能称同硬件八倍加速。Round-Trip在Wall原MPC仅0.88→0.89，需先诊断是否存在规划漏洞。

RoboTrack轻量权重约66MB，307段基准中42段需Ego-Exo4D原权限；15M是轨迹数，Warp非商用且约47GB显存。RoboCap目录可见但manual gate，未取得全量或验证10,000小时；4.5mm手误差是对齐后的9.2分钟留出集指标，非野外真值。CoEvoBench24h/4H20/100美元教师额度，31.23为加权分数非成功率；仓库承认Docker/GPU及final-eval仍有完整性缺口。DeepMind证明位于discoveries分支；改善是形式规范/成本模型下的量子程序资源，非现有硬件实测，部分比较需230GB以上RAM。所有headline结果均为作者/官方，本轮未训练、运行机器人或重查Lean证明。

下一轮追踪：NoPeWorld模式配平、误停与接触扩展；Zing可运行工件及状态—画面一致性；Stereo模型/基准与未见标定；场景审计完整评测和留出泛化；Ego4Gen真实预测闭环与latent更新回归；LS-MBPO代码、数据与同硬件计时；Round-Trip代码和动作和可识别条件；RoboTrack遮挡分层与下游控制；RoboCap访问/manifest与噪声—收益曲线；CoEvoBench部署/评测隔离及完整研究成本；Lean规范覆盖、经典成本和完整搜索日志。

建议阅读 NoPeWorld→场景几何审计→Round-Trip→RoboTrack→CoEvoBench。第一项验证优先50问题逐轮规划失败分解，或20段可访问视频遮挡跟踪。SceneRuler、Beyond Visual Fidelity、PhiJEPA、Skill-JEPA、LDS、Embodied-Harness、Search-RSI、PhysForce和γ-Scape已检索未展开，属于Selection。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-24/)。

## 2026-11-23 地图快照

本期窗口为 2026-11-20 09:00—2026-11-23 09:00（北京时间），与 22 日成稿去重。保留六项：Waddle-1、NAT/LeRobot、Tesla Reality View、Hy4、RoboColosseum 新结果、IsaacSwim。Tesla 22 日晚架构说明为正常新增，其早期上线以及其他漏检的资产/结果按 Retrieval Failure 回补；不把旧论文或晚到新闻当成新首发。

| 问题分类 | 今日映射与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久空间与生成界面 | Tesla 将共享视觉特征分成动作和视频支路 | 画面合理、三维状态正确、被动作利用仍未连通 | 同一表征的状态、渲染、控制三路干预审计 |
| 动作表示与在线执行 | NAT 让因果 token 前缀直接进入执行链 | 动作压缩误差、首动作延迟与控制收益缺少统一预算 | 同策略下测前缀长度、段间跳变和限时成功曲线 |
| 机器人 Agent 与经验 | Waddle 组合云端推理、本地策略、跨尝试上下文 | 单模型能力、记忆学习与调用次数贡献混杂 | 重置协议×记忆×预算的因子实验与留出任务迁移 |
| 跨本体评估 | RoboColosseum 新榜单，Robocurve 公布系统记录 | 评级、平均进度、完整成功和成本容易被混用 | 双评分与站点重采样，测排名与可靠性的分离 |
| 多模态基础模型 | Hy4 开放权重与稀疏推理工程 | 视觉问答、长程工具能力和研究自改进未共同验收 | 对齐 harness/帧数/计算量，建立可审计的科研 Agent 任务 |
| 物理环境与 real-to-sim | IsaacSwim 扩展水下批量仿真 | 近似水动力、真实参数与策略迁移仍有误差 | 系统辨识与跨求解器留出轨迹测试，连接到策略退化 |

近期共同趋势是把能力装进可执行系统和持续评测。真正的空缺是**条件与预算可追溯的因果证据**：改善来自模型、表征、工具、记忆还是更多尝试，必须分别验收。持续研究地图已保留此前几何、材料、视频表征、人类数据与自进化分支，本期新增上述连接，不删除历史证据状态。

工件边界：Waddle 核心 Agent 服务闭源，120 条记录可核对但调用/费用字段为空；81.4% 是平均进度，64/120 是完整成功。NAT 主分支、2.16GB 策略和 tokenizer 可见，权重早于本期，新增为 21 日合并；19ms 论文与约40ms集成测试分开。Tesla 为官方说明，无公开模型工件及独立端到端计时。Hy4 BF16/FP8/基座文件可见，训练配方不完整且自定义许可；RoboColosseum SO101评级1984不等于可靠完成，API显示22.13%完整成功，服务身份未独立审计。IsaacSwim代码/评测协议可见，数值为作者报告，未重跑。

下一轮：Waddle记忆重置与预算配平、原始视频重标和实际账单；NAT严格加载/归一化/前缀一致性与闭环消融；Tesla几何、遮挡、实际延迟和生成支路因果用途；Hy4匹配harness与完整训练数据；RoboColosseum站点重采样和接入身份；IsaacSwim基准原始日志、近似物理误差和策略迁移。阅读顺序 Waddle→NAT→Tesla→RoboColosseum→Hy4。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-23/)。

## 2026-11-22 地图快照

窗口为 2026-11-19 09:00—2026-11-22 09:00（北京时间），与 21 日成稿去重。最新可读 arXiv 公告仍为 20 日。Inkling 2 Mini 的 20 日官方发布按上一轮 Retrieval Failure 回补；WALL-WM 2.0 RoboDojo Preview 的 21 日晚真实权重上传属于正常新增。Direct3D-V3、World-delta、O²LaF、CauSyncVLA、PhyDEX 等来自窗口内既有候选池，保留原提交日期，属于 Selection 调整。

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 原生几何与空间资产 | Direct3D-V3 让 SDF 直接接受几何监督 | 细节提升、粗索引误差、材质与物理可用性仍分离 | 固定粗 mesh，测薄结构与未见视角，再检验接触可用性 |
| 持久世界与证据更新 | World-delta 区分观测与补全，限制局部写入 | 静态纠错与真实对象移动仍会混淆 | 纠错、保留、运动识别三目标的持续空间基准 |
| 视频与跨本体动作 | O²LaF 复用逆、正两种动力学先验；WALL 开放预览资产 | 可解码、视频迁移和真实执行未被共同证明 | 动作交换干预，加上统一闭环与版本接口验收 |
| 在线执行与时延 | CauSyncVLA 用已执行历史更新控制记忆 | 模型耗时、观测年龄、闭环响应、限时成功常被混用 | 固定时钟和 GPU 预算，测延迟扰动与控制退化曲线 |
| 物理推理与感知 | PhyDEX 暴露抓取鲁棒性和隐藏物理信息不足 | 感知失败与不可辨识参数会污染“物理推理”分数 | 固定抓取起点，分层提供历史、力觉与 oracle 物理量 |
| Agent 计算与演化 | Inkling 开放循环深度；SkillPlumber 使用指令覆盖 | 内部计算、诊断信息和重试成本仍未公平配平 | 同权重循环实验，以及覆盖信号的预算匹配消融 |

连续地图中的近期变化是：**视频生成、可执行状态、控制相关表示和评估协议正逐渐成为独立研究对象。** 这提供更清晰的因果拆分，但也要求在模块连接处做实验：好的 mesh 是否改善接触，好的 latent 是否改变策略，正确的指令诊断是否在留出任务上保留收益。表中的机会是基于今日证据的研究推断，尚不是已经验证的结论。


工件边界：Inkling 产品固定三轮，研究模型可变循环，后期训练不同，均已见约20GB权重。Direct3D-V3三档权重已见，粗模型/训练代码待发布，公开版DINOv3/Muon不能沿用论文分数。World-delta未核验到可跑工件；O²LaF代码/权重仍待发布。CauSyncVLA公开约97MB的LIBERO updater与代码，真机权重私有，5.04倍是模型容量而非闭环加速。PhyDEX约89%的失败在投掷前，官方项目404。SkillPlumber是同任务带verifier修复，重跑稳定性、等总成本与留出任务泛化应分别验收。WALL于21日22:42实际上传约24.13GB预览权重，尚无新版结果或匹配loader的验收证明。所有实验数字均为作者/官方，本轮未做训练、付费API基准、大权重下载或机器人复现。

下一轮追踪：Inkling同权重循环与等预算独立验证；Direct3D-V3粗索引/公开版统一评测；World-delta持续更新工件与真实运动识别；O²LaF动作干预和实际开放；CauSyncVLA时间戳/观测延迟与跨骨干接口；PhyDEX固定抓取与多信息条件；SkillPlumber完整prompts/轨迹与跨任务；WALL匹配loader、完整报告、动作归一化和固定初态闭环。SolarWM 20日训练提速公告已跟踪，尚未独立核验硬件与等质量计时。

最小验证优先级：十场景纠错×保留×真实运动 → 动作probe×交换干预×闭环 → 固定抓取的信息充分性 → 同权重循环与指令覆盖的预算消融。ScaleWorld、Streaming-AAA、PGX、Fast-JEPA、SpatialMem、TuringSpace、System-One RSI、TwinLab-Bench与自蒸馏记忆报告已检索未展开，属于Selection；StrideWorld与Tripo宣传按原日期去重。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-22/)。

## 2026-11-21 地图快照

窗口为 2026-11-18 09:05—2026-11-21 09:05（北京时间），与 11 月 20 日成稿去重。最新可读 arXiv 公告批次为 20 日，多数新增论文实际于 19 日 UTC 提交。WM^MLLM 的 18 日论文与实现按 Retrieval Failure 回补；Genie 4、WorldRuler、Phoenix、Z-sight、PhysResponse、LightHarness、Doppel、Grana、F³、AHE-Beta、CDF 与 Neon 未因窗口重叠而机械重列。本期判断是状态、可表达形变、材料响应、动作效应和评估器精度需要分别建模并用独立证据连接。

| 问题分类 | 今日工作与趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久空间与几何 | WM^MLLM 外部 revision/全景状态；Plan4D 从共享 latent 读出 RGB 与几何 | 确定性恢复、语义编辑、尺度精度与真实部署并不等价 | 状态不变量×请求成功×几何对策略贡献的三层审计 |
| 对象交互与 real-to-sim | PRIO 预训练线性形变基；MorphTwin 扩大 bulk/shear 响应 | 形变可表达性、材料可辨识性和物理求解器贡献混合 | 固定几何/材料/外力，分别测表示误差与留出刺激响应 |
| 动作与规则 | AFFECT 匹配动作扰动引起的视觉交叉矩；RIFT 用校准纠偏频率先验 | 预测美观、规则辨识和策略排序仍无共同保证 | 动作扰动×采样频率×校准充分性的统一受控基准 |
| 触觉与跨本体监督 | TacInno 学触觉剩余信息；Awaken-HI 保留原始人体运动 | 新监督、容量、数据规模和 retargeting 误差难分 | 固定资源和机器人数据，比较监督内容与形态差异 |
| 数据和视频分析 | HumanCOIN 意图代理与多频率同步；WeMM 原声音画理解 | 意图冗余、设备/音轨捷径和时间泄漏尚待排除 | 跨设备/操作者留出、音轨替换和时序偏移的配对实验 |
| Agent 诊断与演化 | AgentRoboCritic 局部意图归因；Sage 改变观察分辨率 | 自评偏置、诊断误差、选择噪声与总成本混杂 | 固定候选库和外部验收，联合测 rescues/regressions、迁移与成本 |

工件边界：WM^MLLM 会话引擎不包含视频模型/完整实验输出，首次播放中位 609.4 秒，程序 demo 不代表生成性能；Plan4D 项目代码入口占位，尚无本轮核验的完整工件。PRIO、MorphTwin、AFFECT、RIFT、Sage 未核验到官方可跑实现/完整数据与权重。TacInno 已见 tokenizer/策略权重与约 112 GB 仿真示范目录，部署仍需真实触觉输入；Awaken-HI 推理/权重仍 TODO，Awaken-Human 仅约 17 MB 单录制预览，不能称 50,000 小时全量开放。HumanCOIN 工具与多项门控数据目录可见，L1 gaze 多为推断，EEG 只覆盖 L3 500 小时，尚无意图监督提高策略成功率的证明。WeMM 已见 2B/35B-A3B 权重与模型实现，完整预训练语料未开放。AgentRoboCritic 已见代码、400 条人工测试集、12,844 训练/1,548 验证样本及 critic 权重；Overall Accuracy 67.75% 限制其作为终局验收器的可靠性。所有重点数字均为作者/官方报告，本轮未复现训练或真机。

下一轮追踪：WM^MLLM 完整协议/输出、端点检查误差与生成成功成本；Plan4D 代码/权重及未对齐尺度与闭环任务；PRIO 工件、材料条件与真实接触；MorphTwin 完整数据、材料真值和跨图响应复用；AFFECT 扰动数据、特征盲区和规划收益；RIFT 基准/实现、短校准与规则切换；TacInno 单任务 code/tactile-off 对照及真实部署；Awaken-Human 完整 manifest、代码/权重和等计算量 scaling；HumanCOIN 跨层小时数、同步误差与额外信息价值；WeMM 采帧/音轨/推理模式对照；AgentRoboCritic 跨 actor 和独立人工标注；Sage 完整轨迹、观察更新与固定目标选择偏差。

最小验证优先级：十场景状态/编辑双评分 → 三对象表示×材料交叉刺激 → 动作效应与规则先验的二维实验 → 多模态时间/音轨扰动 → 八候选×二十任务固定外部验收。Fast-JEPA、O²LaF、ActMem、PGX、PhyDEX、TwinLab-Bench、System-One RSI、World-delta 和 SceneAnything 已进候选池，未展开属于 Selection。[当期晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-21/)。

## 2026-11-20 地图快照

本期窗口为 2026-11-17 09:10—2026-11-20 09:10（北京时间），与 11 月 19 日去重。Genie 4 因 18 日产品开放、19 日 API 新入口重访；Neon、CDF 等未识别官方证据按 Retrieval Failure 回补。18 日论文保留原提交日期。核心判断是交互世界开放、可执行状态、控制表征和外部验收同时推进，但相互之间仍需独立实验连接。

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久交互世界 | Genie 4 开放 API；WorldRuler 维护规则、身份与离屏状态 | 视频连贯、可存取状态和真实物理仍分开验收 | 建立规则执行、首次可见、重访和接触的分层测试 |
| 空间与视频表征 | Phoenix 外部双教师；Z-sight 原生 token 未来 | 可解码、被动作读取与真实成功尚未完全解耦 | 同数据/容量下比较教师来源、未来目标和读取机制 |
| 可编辑空间重建 | LightHarness 用光照证据和程序输出场景 | 单视图外观能掩盖错误几何与材料 | 用留出光照、视角和对象插入测可辨识性 |
| 跨本体与人类数据 | Doppel 将身体渲染作为共同视觉接口 | 外参、身体模型和环境响应相互混杂 | 固定动作，交叉扰动标定、身体外观和接触条件 |
| 物理与进度评估 | PhysResponse 测参数/临界事件；Grana 测组合进度 | 参数正确、事件正确和奖励有效性没有共同真值 | 建立状态、事件、进度和策略收益的配对审计 |
| 经验与持续改进 | F³ 学何时注入；AHE-Beta 按需求验收 | 记忆增长与候选增加仍可能引入回归和选择偏差 | 固定候选池，用外部验收测 rescue/regression 与迁移 |
| 数据和 Agent 基础设施 | CDF 编排生成/检查；Neon 展示 harness 差异 | 自动质量分数、有效样本和总成本不等价 | 建立含失败重试、人工复核和下游收益的数据账本 |

本期工件边界：RuleVerse 的 manifest 是 upload_in_progress（103/168 分片），WorldRuler 模型页仍占位且推理代码待发布；Phoenix checkpoint 和多分支可见，但原始准备不全且正式配方 224 GPU；Z-sight 所链仓库 404；Doppel 权重约 33 GB overlay，依赖上游 Wan 且非商用；LightHarness CPU demo 是合成证据；Grana 未确认论文权重/全量训练数据；PhysResponse 补充材料和 F³ 工件待补；AHE-Beta 的 offline demo 不代表真实演化收益。所有模型/机器人数字仍为作者或官方结果，本轮未完整复现。

下一轮优先追踪：Genie 4 API 协议、延迟、价格和独立状态持久性测试；RuleVerse 全量清单与 WorldRuler 推理实现/权重；Phoenix 数据准备、跨基准 checkpoint 与小规模 encoder 对照；Z-sight 公开工件和未来 token 干预；PhysResponse 数据/补充材料及评估器误差；LightHarness 32 输入的等预算重建；Doppel 相机真值与接触/策略收益；Grana 奖励权重和失败恢复标注；F³ 经验库与配对续跑；AHE-Beta 留出任务、需求验收与演化总成本；CDF 自动过滤的物理误判及完整成本。

近期最小实验：十场景离屏规则/存档恢复；未来 token 内容×可信度四格；参数响应×临界事件×进度奖励；十视频三种增强的验收器盲点；八候选×二十任务的独立需求选择。保留历史快照，不把产品开放、文件存在、渲染质量或脚本 demo 升级为闭环成功。

## 2026-11-19 地图快照

本期按 2026-11-16 10:30—2026-11-19 10:30（北京时间）检索。相对 11 月 18 日成稿，仅在有新版本、代码/权重、基准结果或独立审计证据时重复；π⁴、RelayWAM、RFW-S、CWM2、FastFrames、ScaleVLA、HubEgo、Hidden Variables、Resolution、GPT-6.2 与 CloudRobo-WM1.2 没有新的足够强工件，因此不机械重列。本期横跨“可观测状态—可执行世界—未来信息读取—接触与跨本体接口—评估器分辨率”，核心新增是 RWM 独立审计和机器人原生长时交互接口。

| 问题分类 | 今日工作与趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 世界模型审计与不确定性 | RWM 同时测一步、长时 rollout、策略、剪枝和置信度 | 预测指标与策略成功的排序不稳定；覆盖率远离名义校准 | 建立 prediction→policy→calibration 三层统一审计协议，并跨本体复用 |
| 机器人原生长时视频 | DreamFAR 用接触关键帧、KV cache、流式 DiT 支撑分钟级交互 | 权重、真实闭环成功、数据许可证和低价硬件路径未完整开放 | 同一动作轨迹比较 10 秒视觉质量、60 秒状态漂移与策略成功 |
| VLA—Agent 工具接口 | InteractVLA 暴露几何目标/相机反馈；ForceHarness 暴露力与物理摘要 | 额外重规划、API 延迟、接口误差和成功率尚无统一成本账本 | 做 geometry/force 双接口的诊断、回退和成本一致性基准 |
| 4D 与跨本体动作 | TCP4D 用 TCP SE(3) 连接视频、场景与 retargeting | TCP 误差、接触约束和关节控制成功仍分离 | 人类视频→TCP→关节策略的三阶段留出评测 |
| 结构化空间与反应场景 | JointGV 纠正 scene graph 漂移；驾驶 WM 让背景车辆对 ego 反应 | 节点误差、渲染误差、规划风险和真实安全没有共同真值 | counterfactual scene edit×closed-loop policy×risk 的统一基准 |
| 手控交互视频 | LynnReal-Hand 将手动作与相机姿态作为交互视频条件 | MANO/FVD 与真实接触、物体动力学脱节 | 手轨迹扰动、身份保持、接触事件和机器人控制的联合评测 |
| Agent 自演化与评估器 | Self-Org 让模型自发组织学习循环；Resolution 研究选择器分辨率 | 候选生成、噪声、成本与 transfer 混在一起 | 固定候选池与留出机制，测“可检测的最小改进”曲线 |

本期优先验证：CPU 复现 RWM 的短/长时差异；用公开 sample 审计 DreamFAR 的延迟与状态漂移；冻结同一 VLA 做 InteractVLA/ForceHarness 双接口四格实验；用 20 段视频检查 TCP4D 的 TCP—接触—retargeting 链。保留历史快照，不把作者或官方报告自动升级为第三方验证。

## 2026-11-18 地图快照

本期按 2026-11-15 13:40—2026-11-18 13:40（北京时间）检索；以最近可核验的 11 月 15 日成稿去重，保留 16、17 日缺口。跨层问题是“状态是否可靠—信息是否被用到—改进是否能被测出”，不以预测、渲染或单一榜单代替闭环成功。

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 4D 状态与动态几何 | π⁴ 将几何、相机、尺度、轨迹统一 | 相机运动、物体运动与下游控制误差仍纠缠 | 固定场景和动作，分离几何漂移、轨迹误差与策略失败 |
| 可控生成与持久世界 | CWM2 显式状态；FastFrames 压缩响应链路 | 吞吐、响应、持久性和物理正确性尚未统一 | 同一代理世界比较状态误差、重访一致性和 p95 响应 |
| 可变形生成仿真 | RFW-S 将校准与留出刺激验证分开 | 材料真值、跨求解器与完整性指标不足 | 校准刺激×验证刺激×求解器的交叉物理协议 |
| 预测表征到动作 | RelayWAM 建立读取通道；ScaleVLA 扩大冻结骨干 | 可解码信息、因果使用和规模收益尚未分离 | 未来监督×读取结构×骨干规模的等预算消融 |
| 人类数据与机器人质量 | HubEgo 扩展熟练工作；Hidden Variables 审计采集 | 多样性、标定一致性与动作语义缺因果对照 | 环境留出×标定漂移×跨本体接口的迁移曲线 |
| Agent 与自演化 | Resolution 审计选择噪声；GPT-6.2 改善能力／成本 | 更强候选与更准选择器的贡献混在一起 | 固定候选池，比较模型升级和重复评估预算 |
| 原生 WAM 与开放边界 | WM1.2 强调异构监督和多推理模式 | 官方叙述、可下载工件与可比评测仍有距离 | 建立 observation／action mask／mode 的版本化验收契约 |

## 下一轮追踪

- 2026-11-18 新增：π⁴ 的 0.5B 共享几何／运动与公开非商用权重；RelayWAM 的未来信息因果使用；RFW-S 的 100,000 生成资产与 83,365 通过交集；CWM2／InvokerRender 推理代码权重；FastFrames 的解码器／KV 修复器；ScaleVLA 的 552B 冻结编码器；HubEgo 首批 10,124 小时；真实数据标定与遥操作隐藏变量；Resolution Hypothesis 的选择器噪声审计；GPT-6.2 官方发布；CloudRobo-WM1.2 从预告推进到正式发布。
- 工件优先补查：RelayWAM 的代码与策略；RFW-S 的实际下载、许可证、材料测量与跨求解器验证；CWM2 长演示质量策略、训练代码和对齐数据；FastFrames 在统一硬件下端到端延迟；ScaleVLA 完整策略与固定数据；HubEgo 分批内容与真实机器人迁移；Hidden Variables 的原始实验数据；Resolution 的完整候选池／轨迹；CloudRobo-WM1.2 权重、代码、许可与榜单协议。
- 近期最小验证：25 帧动态几何与相机重访；未来监督×读取结构四格；20 资产留出刺激；8 候选×20 任务重复评估。固定版本、硬件、种子、测试与成本账本，再谈跨层迁移或规模收益。

## 2026-11-15 地图快照

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 开放 WAM 与跨本体动作 | Praxis-1 把视频未来、动作 expert、DROID/YAM/SO-101 和 LeRobot 接口放入一个可下载包 | 27B 推理成本、动作 head、长时任务和真实硬件适配仍缺独立对齐 | 固定视频 backbone，比较 action head、LoRA、NVFP4 和 embodiment projection 对跨本体成功率与成本的独立贡献 |
| 可执行 4D 世界与生成式渲染 | WorldDraft 用代码构造世界、视频模型渲染外观，并分别计分 preservation、realization、persistence 和 leakage | renderer 分数与真实物理接触、策略成功和长期状态仍未连接 | 将 WorldDraft 指标与 Atlas/Spatial Foundry 的几何重访、接触预测和下游策略放进同一三层协议 |
| 物理语言与视频表征 | PhysCapBench 用 1,500 个序列和七个 physical dimensions 评估 caption 是否保留接触、事件和状态变化 | 可见信息、语言压缩、跨本体动作和真实控制之间缺少因果归因 | 建立 caption precision/recall → video latent quality → closed-loop success 的冻结模型链路 |
| Agent 验收与持久场景 | Reins 用 guarded chain、narrator、3D tools 和 scene twin 处理长时真机；Praxis-1 计划与快速策略形成互补 | API 延迟、旁观者误判、场景 twin 误差和外部副作用尚无统一成本账本 | 在 resettable harness 中统一记录 success、rollback、narrator lag、token、wall-clock、twin error 和 transfer |
| 世界模型规划与动作连续性 | Rethinking Actions 把 expert temporal structure 放进 GP prior，ActWorld-JEPA 把 latent future 放进 candidate reranking | 预测质量、动作连续性、候选覆盖和真实成功仍由不同指标表示 | 做 action history × future latent × planning budget 三因素冻结实验，并报告长时失败阶段 |
| 低算力 world-model RL | BlinkMimic 把 differentiable simulation、failure-directed reset 和 CUDA graph 压到单卡分钟级 | 单一动作库和仿真结果无法证明真实 humanoid 鲁棒性 | 统一 fit/tail/iteration 账本，跨 MuJoCo、Newton、Genesis 和不同动作库做可迁移性验证 |
| 证据与发布基础设施 | Praxis、WorldDraft、ActWorld、BlinkMimic 公开了不同层级的代码、权重、数据和评测脚本 | 论文、artifact、revision、runtime、seed、成本常常分散在不同页面 | 为 world model/VLA/agent 建立 provenance lockfile，要求每个数字绑定版本、输入、硬件和验收器 |

## 下一轮追踪

- 2026-11-15 新增：Praxis-1 的 SO-101/NVFP4/LeRobot artifacts；WorldDraft 的 48 executable worlds、432 paired cases、Apache-2.0 代码与 805 MB HF 数据；PhysCapBench 的 1,500 序列与七维物理标注；Reins 的 guarded chain/narrator/scene twin；Rethinking Actions 的 LG-DKGP 与五任务权重；ActWorld-JEPA 的 PC-JEPA/R³ 选择器和 NAVSIM/nuScenes artifacts；BlinkMimic 的单 RTX 4090 三分多钟配方。
- 优先补查：Praxis-1 SO-101 真机或硬件在环日志；WorldDraft 与真实接触或策略成功的桥接；PhysCapBench 数据 revision、许可证和 caption-to-policy 归因；Reins 代码及 narrator lag；Rethinking Actions 的真实机器人迁移；ActWorld-JEPA 的非官方 GPU 复跑；BlinkMimic 的多动作库和真机部署。

## 2026-11-14 地图快照

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久空间世界与可编辑场景 | Atlas 开放 Viewfinder、Chisel、API 和 splats-to-mesh；Spatial Foundry 把相机、几何、实例和场景编辑放入统一坐标 | 生成世界的几何一致性、物体持久性、物理接触和长期重访仍未统一计分 | 建立 camera-held / scene-held / object-edit 三联协议，联合测重投影、实例位姿、接触和策略成功 |
| 几何基础模型与 3D/4D 重建 | Kosmo-GFM 用 GFM、PoseEngine、KosmoWorld 连接学习先验、全局优化和 3DGS/4DGS | 深度、位姿、scene flow 和下游策略收益仍然分离 | 固定输入视图与优化预算，比较 geometry prior、bundle optimization、4D flow 对闭环导航的独立贡献 |
| 真实场景与物理 AI 数据 | Ropedia Xperience 2 用 LiDAR + HOMIE 生成 real-to-sim、重定向、虚拟遥操作和长时轨迹，首批 126 场景已上线 | 批次版本、腿部缺失、模型生成语言和静态场景假设会影响可迁移性 | 用同一场景做 human-only、retargeted、virtual teleop 三组数据，估计环境规模与行为规模的因果曲线 |
| 跨本体动作接口 | SALA 用语言软邻域对齐 latent action，EgoX 用统一 frame 和 dreaming 共享 dynamics | 语言描述、动作锚点、形态差异和真实接触尚未完全解耦 | 建立 action semantics、latent geometry、control success 三层跨本体 benchmark |
| 空间记忆与长时执行 | STVLA 将几何 token 放入 bounded temporal memory，ACE-CaP-0 将示范与仿真经验写入冻结代码 | 进度、记忆、程序和外部验收缺少统一成本账本 | 同一 VLA/agent 上比较 geometry memory、event memory、program memory 和重规划预算 |
| 局部未来表征与可控视频 | ProtoVis-Nav 用 projected local target feature 对齐 waypoint，BWM-Forge 用 Blender scene program 控制机器人视频 | 局部视觉想象和视频 realism 尚未证明可转成真实飞行或接触动作 | 用相同 motion、不同 camera 和 object edit 做 feature alignment、生成一致性与闭环成功的三层实验 |
| Agent 自演化与评估器 | ACE-CaP-0 的 demonstration/simulation on demand 与 Anthropic Anvil 的 attack-evaluate-fix loop 都把经验回写执行系统 | 评估器错误、外部副作用、长期成本和跨任务保留率仍缺统一协议 | 设计 resettable agent harness，联合记录 success、rollback、token、wall-clock、verifier error 和 transfer |
| 证据与发布基础设施 | Atlas 无权重但有 API，Ropedia 有数据批次与 license，SALA/EgoX/STVLA 论文和项目页先于代码 | 产品、论文、代码、权重、数据与第三方结果常来自不同版本 | 为 world model/VLA 建立 provenance lockfile，要求每个数字绑定 revision、artifact、runtime、seed 和成本 |

## 下一轮追踪

- 2026-11-14 新增：Atlas 11 月 12 日开放工具与 API；Spatial Foundry 5,280 个可编辑住宅场景；Kosmo-GFM 的 GFM/PoseEngine/KosmoWorld；Ropedia Xperience 2 首批 126 场景约 1.07 TB、CC BY-NC 4.0；SALA 的 2,678 小时人类视频与语言对齐 latent；EgoX 的 MXT+ 与 embodiment dreaming；STVLA 的几何 temporal memory；ACE-CaP-0 的冻结代码策略；ProtoVis-Nav 的公开 checkpoint 与 AirSim/UE4；BWM-Forge 的 Apache-2.0 Blender pipeline；Anthropic Anvil 的 evaluator-guided red-team。
- 优先补查 Atlas 的长期几何/物理一致性、Spatial Foundry 完整数据批次、Kosmo-GFM 代码与权重、Ropedia 坐标注册和许可证、SALA/EgoX/STVLA 的公开实现、ACE-CaP-0 的可运行代码、ProtoVis-Nav 的真实或硬件在环评测、BWM-Forge 的物理有效性、Anvil 的公开可审计替代协议。

本地图按“感知与状态 → 转移预测 → 规划与执行 → 学习闭环 → 评测与基础设施”组织。每期快照保留历史判断，不把作者或官方报告自动当作独立验证。

## 2026-11-13 地图快照

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 动作表征与世界模型接口 | OnlyAct 用 V-JEPA 2 抽取 scene-invariant latent action；BEHAVIOR WAM 方案用 stage、skill 和候选动作连接世界预测与执行 | action expressiveness、scene leakage、物理因果和真实动作可执行性仍由不同指标衡量 | 建立 action representation × scene invariance × counterfactual rollout 三层协议，并做跨本体留出 |
| 无动作人类视频与跨本体 | Ego Guidance 用 future visual state，DexSeed 用 grasp prior 与 physics rollout，将人类经验转成机器人训练信号 | 视频量、动作标签、手型差异、仿真接触和视觉多样性相互纠缠 | 固定机器人数据和计算预算，比较 raw action、future state、contact prior 三种接口的迁移曲线 |
| WAM 长时状态与推理预算 | BEHAVIOR WAM 方案使用 progress estimator、skill routing 和 rolling inpainting；ExRL 学习 execution length | stage、时间、动作候选和重规划成本缺少统一账本 | 做 stage semantics × execution length × refinement budget 三因素冻结 checkpoint 实验 |
| Agent safety 与闭环验收 | LEASH 把 task/action/commit 三个 gate 接到 RoboRisk 五类风险；One Policy 用冻结 practice session 路由 agent | reviewer 误判、外部副作用、练习成本和安全收益仍未长期闭合 | 构建 resettable agent-robot harness，统一报告 harm、safe success、API cost、rollback 和 transfer |
| 游戏与桌面数据 | Game-Enhanced 用事件和 foresight 预训练 InternVLA-A1.5 | 游戏事件与物理动作存在接口鸿沟，收益可能来自额外训练预算 | 做 events-only、foresight-only、联合目标和随机事件的等预算对照 |
| 记忆与任务进度 | Memory Clock 的 null-event 审计与 BEHAVIOR 的 stage estimator 都说明时间不能代替状态 | 无事件延迟、重复动作、隐藏状态和阶段边界缺少统一测试 | 把 null-event、hidden-memory、stage confusion、execution length 放入同一长时基准 |
| 工业 persistent world 与真实部署 | HolidayFactory 作为窗口外边界线索，LEASH 和 BEHAVIOR 提供可审计闭环基础设施 | 模拟器成功、持续作业 throughput、能耗和真实安全仍缺跨系统证据 | 建立 persistent-scene benchmark，要求重置前后任务顺序、接触、能耗和安全同时正确 |

## 下一轮追踪

- 2026-11-13 新增：OnlyAct 的 V-JEPA 2 action encoder、Apache-2.0 代码与 checkpoint；LEASH/RoboRisk 的 92+13 任务目录、3,312 仿真结果与 Hugging Face 数据集；ExRL 的 execution-length adapter、真实 π₀.₅ 适配和公开代码；DexSeed 的 25,270 物理 rollout 轨迹、代码待发布与真实 grasp demo；Ego Guidance 的 SPAR、975 小时过滤 Ego4D 与 Open-AoE scaling；BEHAVIOR WAM 第二名的 stage estimator/skill routing；Game-Enhanced 的 event/foresight 预训练；One Policy 的冻结 Astra practice route。

本地图按“感知与状态 → 转移预测 → 规划与执行 → 学习闭环 → 评测与基础设施”组织；每期快照保留历史判断，不把作者/官方报告自动当作独立验证。

## 2026-11-12 地图快照

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 物理可检验世界预测 | PAN 2 用结构化状态和视频模拟多步计划；NTT 用质量、姿态、速度与运动方程筛选候选动作 | 模拟画面、物理状态、候选排序和真实闭环仍由不同系统提供 | 建立状态—视频—动作三层基准，要求候选排序和中间接触同时正确 |
| 4D 场景与几何补全 | UGG 统一 RGB、深度、相机 ray map 与 test-time search | seed、caption、稀疏观测和几何真值的影响尚未分离 | 构建稀疏视角、隐藏表面、相机误差和下游策略的联合评测 |
| WAM 接口与推理预算 | MetaWAM 压缩 robot signals；Elastic-WAM 选择未来 refinement；Long-WAM 刷新长历史 checkpoint | 表示压缩、未来预测、动作成功和总墙钟缺少等预算归因 | 在同一 WAM 上做 latent interface × history × refinement budget 三因素实验 |
| 交互状态与动力学适配 | LaST0.5 引入 interaction-centric latent；Few-Shot Residual 用三回合修正部署动力学 | 预测误差、接触状态和现场特异性适配容易混在一起 | 用冻结 world model、质心/摩擦 shift 和真实回合分离三者贡献 |
| 记忆与任务进度 | Memory Clock 用 null event 证明时间采样会产生 phantom progress | 记忆索引、事件边界、延迟和可见状态缺少统一不变性测试 | 设计 null-event、hidden-memory、clock-scaling、event-index 四联协议 |
| 跨本体与人类经验 | CIALLO 用 intent codec 做本体校准；Ego Guidance 用无动作人类视频监督未来表示 | 形态差异、视觉先验、动作接口和数据质量仍相互纠缠 | 固定数据与计算预算，比较 intent、future representation、raw action 三种接口 |
| Agent 自演化与验收器 | FGSE 把 lesson 视作可证伪假设；PAN 2 让 Agent 比较模拟计划 | verifier 错误、probe 过拟合、外部副作用和长期成本未闭合 | 将临时状态、世界模拟、外部验收和回滚统一到同一长期基准 |

## 下一轮追踪

- 2026-11-12 新增：PAN 2 29B checkpoint、概念状态与视频生成接口、长计划失败和 GPU 成本；NTT physics control adapter 的论文、代码、动作候选与 OBJ3D 细节；UGG 30 GB 权重的跨 seed 几何复验；MetaWAM 三组 checkpoint 的真实推理和上游数据许可；Elastic-WAM 的代码与速度边界；Long-WAM 19.2 秒 checkpoint 的独立评测；Memory Clock 的跨模型 null-event 协议；CIALLO 的 one-record calibration 和 FGSE 的 verifier 复核。

## 2026-11-11 地图快照

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 动态空间世界与持久状态 | WanderBench 测源事件与动态重访，Compass 1 激活长时空间历史 | 可见外观、离屏事件和检索状态缺少共同真值 | 固定事件时间与相机路线，构建动态重访的状态级评测 |
| 可执行生成与仿真 | SoftPAT3D 生成可变形初始状态，Steel 支持异构批次 | 生成合法性、接触精度和下游学习收益尚需联合验证 | 同资产、同接触设置下比较生成流程与求解器对迁移的贡献 |
| 人类经验与跨模态动作 | SWAM 系统研究语言、视频、UMI 与机器人监督 | 数据质量、模态配比、算力和模型结构仍可能混杂 | 等数据等计算下估计标注细度和动作锚点的迁移曲线 |
| 跨传感器接触表示 | LingBot-Touch 复用冻结编码器，真实策略获得增益 | 几何标定、掌面覆盖和跨硬件误差尚未闭合 | 表示、布局和传感器物理的因子化留出测试 |
| 世界反馈与 Agent 学习 | RoboScript、Fable 5.2 将模型、工具和任务记忆连接 | 示范数量、世界交互和推理预算缺少统一记账 | 固定模型与工具，比较上下文、权重更新和两者组合的成本曲线 |
| 可靠部署与自演化基础设施 | Gemini 2.5 测物理约束，InfraRSI 验证系统改动 | 试点可靠性、验收器充分性和总成本仍需长期证据 | 独立验收器下做长期扰动、失败恢复和收益摊平评测 |

## 2026-11-10 地图快照

| 问题分类 | 今日工作与近期趋势 | 尚未解决的 gap | 可形成论文的机会 |
|---|---|---|---|
| 人类经验与跨本体动作 | GR00T 2、MR0、HiPHI-Hand 将人类视频、UMI、机器人和手部 mocap 接到统一动作接口 | 人类视频数量、动作可执行性、形态接近度、后训练预算纠缠 | 固定机器人数据和参数预算，做 human-only / robot-only / joint future-action 的跨本体因果曲线 |
| 对象中心空间状态 | ObjectWorld 用完整物体流替代直接机器人动作，刚体和柔性物体共用接口 | 自动几何、隐藏表面和真实时间尺度误差还没有闭合 | 在同一控制器下比较 visible flow、full-object flow、goal pose，独立测 hidden-surface 和闭环成功 |
| 语言条件世界模型 | Tiresias 把指令、候选动作和视频想象放进 LCWM-Bench | 36 秒级想象成本与真实控制收益不匹配，unseen 域仍从 63 降到 51 | 训练小型 ranker/latent predictor，测想象预算、候选覆盖和真实任务成功的校准曲线 |
| 隐式空间预见与规划效率 | DexForesight 把世界预测蒸馏进策略；WARP-JEPA 把在线 GD 改成 amortized proposer | probe/仿真增益是否能转为接触和长时真实收益 | 对同一冻结 world model 做 explicit future、query alignment、amortized planning 三因素实验 |
| 视觉—触觉—动作对齐 | BAT-WAM 用连续 bridge 恢复缺失触觉，并把状态加入 WAM | 触觉预测、动作执行和传感器布局仍可能共变 | 同手型/跨手型、同物体/留出物体下，测 touch prediction 对控制的独立贡献 |
| 可执行空间推理 | Spatial Harness 用 physics engine 执行视角变换；DexBench 计划按 Object/Physics/Spatial 评测 | 估计状态错误、执行正确、任务成功尚未在同一协议中拆开 | 建立状态—执行—策略三层 benchmark，分别冻结位姿、物理和任务验收器 |
| Agent 与自演化 | REINS 把 LLM 规则 grounding、verification、memory consolidation 放进实时规划 | 记忆增长不等于权重能力增长，感知和真实控制仍被抽象 | 固定外部验收器，报告规则覆盖、LLM 调用率、完整成本与跨场景保留率 |
| 可复现性与基础设施 | MR0 的 manifest、WARP-JEPA 的 checkpoint contract、WorldFoundry 的 evidence-aware scorecard | 代码、权重、数据、环境和结果常来自不同 revision | 为 world model/VLA 建立 provenance lockfile，并对每个分数标注 artifact、runtime、seed 和成本 |

## 2026-11-09 地图快照

| 问题分类 | 今日工作与近期趋势 | 未解决 gap | 可形成论文的机会 |
|---|---|---|---|
| 空间表征进入基础模型 | SLA 以 OmniVGGT 对齐中间视觉 token，把空间监督放进 continual pre-training 与 post-training | 教师质量、标定缺失、数据混合和下游适配成本仍纠缠 | 固定 VLA 与数据预算，做空间对齐阶段、标定可用性、state dropout 的因子化曲线 |
| 世界模型后训练 | RoboImagine 用候选未来的语义/视觉反馈；WAM-Sim 用持久 memory 约束在线 RL | 预测指标、任务进度、策略排名和物理真实性尚未闭合 | 同一动作序列下，比较 semantic/visual/world-state 反馈对真实闭环成功的预测力 |
| 语义纠错与人机对齐 | OopsieRecover 将少量人类干预变成 gated correction cost，并迁移到新姿态/场景 | 语义点集难表达接触力、隐变量和候选动作缺失 | 统一纠正库并加入触觉/力反馈，测程序蒸馏到小 VLA 后的迁移 |
| Agent 评测与部署 | RoboARCade 分离策略选择、精细执行、记忆和错误成功声称；VFlash 关注生成式策略效率 | 仿真、接口和 API 版本改变总分，预测收益尚未闭合到真实控制 | 固定接口和价格，联合测候选预算、错误声称、world-model 预测与闭环成功 |
| 传感器现实性 | VisionSIM 把 event、SPAD、iToF、热成像测量过程放进仿真 | open-loop 传感器误差还没有接到长期控制失败 | 传感器参数扰动到抓取/导航失败的可追溯链 |

## 2026-11-08 地图快照

| 问题分类 | 今日材料与近期趋势 | 未解决 gap | 可形成论文的机会 |
|---|---|---|---|
| 可辨识状态与世界生成 | GPWM、Cosmos Interactive Simulation、MetricTrail、La-JEPA、Scientist World | 状态、生成、控制和外部验收仍被不同数据/模型共同改变 | 状态表示、预测指标和动作成功的等预算因果审计 |
| 空间数据与接触 | ToyBlocks、Cosmos SimBimanual、MetricTrail | 接触真值、动作契约和尺度/标定仍缺少统一报告 | 物理接触与视觉相似分开计分，做跨引擎复核 |
| 人机与跨本体 | GPWM、La-JEPA、ToyBlocks | 数据来源、动作形态和真实部署规模相互混合 | 固定本体差异与数据量，估计跨本体迁移曲线 |
| 自主科研与 Agent | Scientist World、Anthropic memory | 任务发现、实现器、记忆和验证器共同演化 | 冻结外部验收并报告完整成本、轨迹和未解锁样本 |

## 2026-11-07 地图快照

| 问题分类 | 今日工作与近期趋势 | 未解决 gap | 可形成论文的机会 |
|---|---|---|---|
| 持久空间与动态记忆 | Frameboy、PlayGen2；空间上下文与显式状态两路推进 | 重访一致、视野外动态、接触正确性缺少统一比较 | 同观测、同预算下比较像素递归与显式状态，并分离渲染错误 |
| 人类经验与跨本体对齐 | Open-HumanWAM、Liber-0；数据覆盖和动作锚点结合 | 数据小时数、动作精度、硬件接近和计算量相互混合 | 固定数据量与预算，估计动作标注质量及形态差异的迁移曲线 |
| 几何状态到动作 | Spatial-UMI-Dream，连接 UMI / WAM | 深度质量收益与标定、视角及接口转换贡献难分 | 深度尺度和外参受控扰动，区分几何推理与视觉捷径 |
| 视频表示的控制效用 | Motion-guided regularization，连接 JEPA / LeWM | 分布不塌缩仍可能忽略任务动态 | 任务状态与背景独立干预，以闭环后果检验潜变量 |
| 自改进与长期执行 | Criteria Exposure、BudgetMix、Anthropic memory | 验收适应、重试预算、记忆整理计算共同改变分数 | 冻结外部判据，联合报告预算曲线、记忆成本与跨任务保留 |
| 研究基础设施 | LeRobot 0.7、持续跟踪 Genie Sim / SimuGuard | 包可安装、资源可见与任务成功之间仍有距离 | 流式数据、动作转换和远端运行的语义一致性审计 |

## 下一轮追踪

- 2026-11-11 新增：Gemini Robotics 2.5 工业统计与 ASIMOV 门槛；Steel 固定 Newton revision、reuse_kinematics、接触误差和训练墙钟；RoboScript rehearsal/API 总成本及真机部署代码；LingBot-Touch 4K 主表与公开编码器、全量数据；SWAM 主权重、UMI 和分批数据完整性；WanderBench 专属评分/视频包；SoftPAT3D 可执行资产；Compass 1 十二月交付；Fable 5.2 同预算机器人评测；InfraRSI 完整审计和许可。
- 2026-11-10 新增：GR00T 2 主代码/权重与 Human-1M-100K 的训练契约；MR0 固定 HF revision、Rollback/事件记忆复现；ObjectWorld 完整数据与 flow-to-action 代码；Tiresias 小预算 ranker/想象验证；DexForesight 真实遮挡和 query alignment；BAT-WAM 代码与 HTBench；WARP-JEPA held-out 任务与小 GPU 复现；REINS 感知噪声与外部成本；Spatial Harness 代码落地；RLWRLD DexBench 资源计划。
- 2026-11-09 新增：SLA 的完整训练代码/数据/权重闭合、OmniVGGT 教师和 state dropout 复现；RoboImagine 预测指标到闭环任务进度的桥接；OopsieRecover correction program 的触觉扩展；WAM-Sim memory 与 online RL 的独立归因；VisionSIM 传感器误差到控制失败链；RoboARCade 单任务成本与错误成功声称；VFlash TensorRT/算法收益分离。
- 2026-11-08 新增：GPWM 完整代码／权重／ParticleWorlds、视觉到粒子及噪声搜索的独立归因；ToyBlocks 完整数据验收、oracle 四组与接触真值；Cosmos 训练／观测接口、59D 动作契约及策略排名有效性。
- 2026-11-07 新增：Frameboy 低延迟与长期动态独立量化；PlayGen2 全图/局部状态审计及完整训练包；Open-HumanWAM 50K 上传完整性、Goal 后训练与 Vanilla 回合数协议；Spatial-UMI-Dream 预训练数据、深度扰动与动作转换；Liber-0 独立任务验收、精确动作数据占比与开放资源。

## 历史来源

- [2026-11-12 晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-12/)
- [2026-11-11 晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-11/)
- [2026-11-10 晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-10/)
- [2026-11-09 晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-09/)
- [2026-11-08 晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-08/)
- [2026-11-07 晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-07/)
- [2026-11-03 晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-03/)
- [2026-11-01 晨报](https://he609.github.io/ai-daily-briefing/reports/2026-11-01/)
