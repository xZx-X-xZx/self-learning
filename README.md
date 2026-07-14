# self-learning

https://patents.google.com/patent/US7206058B2/

https://wap.opticsjournal.net/Articles/OJ99502c42b29da23a/FullText?alichlgref=https%3A%2F%2Fyuanbao.tencent.com%2F#Ref_32

双远心成像装置  
<img width="1006" height="419" alt="b883194993018001ff2fdb5298b9c664" src="https://github.com/user-attachments/assets/95df0d23-2927-4e81-8d66-1a72975c21ba" />


leveling map
<img width="1416" height="953" alt="image" src="https://github.com/user-attachments/assets/78660bc5-28b1-4ff0-87a1-dd705db711bf" />

<img width="1270" height="575" alt="image" src="https://github.com/user-attachments/assets/e6323c51-be99-4320-80fb-d420ee5af094" />

好，这次一次性发完整，不再断。


------

ASML XT:400L 调平传感器（LS）测量原理详解

基于 US6674510（Jasper/Loopstra/Modderman, 2004）


------

1. 概述

LS（Level Sensor）是光刻机中负责在曝光前测量整片晶圆表面形貌（height map）的子系统。它不与投影物镜同轴（off-axis），与曝光并行工作，是双工件台实现高产能的关键之一。

本文档以 ASML TWINSCAN XT:400L 及其同期专利 US6674510 为代表，讲解该代 LS 的完整测量过程。


------

2. 整体架构

光源111（宽谱600–1050nm）
  ↓
照明光学112（均匀化）
  ↓
投影光栅113（113a主光栅阵列 + 113b捕获孔）
  ↓
全反射双远心投影镜114（避色差）
  ↓
晶圆表面（形成周期条纹像）
  ↓（反射）
偏光片21（转线偏）
  ↓
Wollaston棱镜22（劈成O/E两束，空间错P/2）
  ↓
探测光栅23（周期P，elongate）
  ↓
探测器25(O)、26(E) → 处理器27 → 高度h



------

3. 关键元件及功能

元件	标号	功能
光源	111	宽谱600–1050nm，LED或激光二极管阵列，目的：抹平薄膜干涉的波长依赖性
照明光学	112	透镜+镜组合，均匀照亮投影光栅113
投影光栅	113a	Elongate光栅，栅线平行长轴，可分多段→多spot阵列；绕轴转小角避wafer结构莫尔
捕获孔	113b	单孔，在扫描方向上位于113a阵列之前，用于Capture粗测（±250μm）
投影镜	114	全反射双远心，仅用反射镜，避免宽谱色差
偏光片	21	把返回光转为线偏
Wollaston棱镜	22	双折射棱镜，把线偏光劈成O/E两束，空间错开P/2（~15μm）
探测光栅	23	周期P≈30μm，elongate，与O/E两束形成莫尔
探测器	25(O)、26(E)	每spot两路，读O光和E光的总光强
处理器	27	做差分/归一化，输出高度


------

4. 自变量与因变量

层级	变量	角色	关系
物理	晶圆高度 z	自变量	要测的值
物理	晶圆反射率 R	干扰变量	随膜层变化，需消除
光学	像移 Δx	中间因变量1	Δx = 2·Δz·tanθ
光学	O/E相位差	中间因变量2	由Δx决定，反相
光学	光强 I_o、I_e	中间因变量3	I = A + B·cos(φ)
算法	差分信号	中间因变量4	I_e − I_o，消A
算法	归一化信号	中间因变量5	(I_e−I_o)/(I_e+I_o)
输出	高度 h	因变量	h = 标定曲线(归一化信号)

因果链：z → Δx → 相位差 → I_o/I_e → 差分/归一化 → h


------

5. 测量过程（分步）

5.1 投影：在晶圆表面形成周期条纹

• 光源111发出宽谱光（600–1050nm）

• 照明光学112均匀照亮投影光栅113a

• 113a是elongate光栅，栅线平行长轴，周期P≈30μm

• 113a被"divided"成多段 → 每段对应一个测量spot（XT:400L为多spot阵列，具体数量未公开，后期钉为9）

• 113a绕光轴转小角 → 投到晶圆上的栅线不平行X/Y轴，避免与晶圆结构发生莫尔干涉

• 投影镜114（全反射双远心）把113a的像成像到晶圆表面

• 同时，113b（捕获孔）在扫描方向上游投出一个单独的capture spot

5.2 反射：晶圆表面返回携带高度信息的条纹像

• 晶圆表面反射条纹像

• 反射光携带了高度信息：高度变化Δz → 条纹像在探测面横向平移Δx

• 平移量Δx = 2·Δz·tanθ，线性关系

5.3 分光：Wollaston棱镜劈出O/E两束

• 返回光经偏光片21转为线偏

• Wollaston棱镜22利用双折射效应，将线偏光劈成O光和E光

• O/E两束从Wollaston出射时有一固定夹角（~0.01rad量级）

• 传播至探测光栅23面时，O/E两束空间错开半个周期（P/2 ≈ 15μm）

• 错位量由Wollaston分离角和出射面到探测光栅面的距离共同决定（几毫米）

5.4 探测：两路探测器读取光强

• O光和E光分别与探测光栅23形成莫尔条纹

• 由于错开P/2，两路莫尔信号天然反相（0° vs 180°）

• 探测器25（O路）和26（E路）分别读取总光强：

  • I_o = A + B·cos(φ)

  • I_e = A − B·cos(φ)

• 其中φ ∝ Δz，A含光源功率和反射率均值，B含反射率

5.5 解算：处理器输出高度

• 处理器27做差分：I_e − I_o = −2B·cos(φ) → 消A

• 做归一化：(I_e − I_o)/(I_e + I_o) → 部分消B

• 查标定曲线（per-spot per-stack gain table）→ 输出高度h

• Capture/Fine双模式：113b粗捕（±250μm）→ 113a精测（±5.5μm，精度~10nm）


------

6. 抗工艺相关性设计（这代的三条腿）

手段	针对	原理
宽谱光源600–1050nm	薄膜干涉的波长依赖性	不同波长干涉极值位置不同，宽谱平均后反射率随膜厚变化曲线被搓平
全反射投影镜114	宽谱色差	折射系统色差无法在宽谱下消除，全反射回避
光栅转角（113a绕轴转小角）	晶圆结构莫尔干扰	栅线不平行X/Y，不与晶圆上沿网格方向的器件结构发生莫尔


------

7. 与后期NXT代的关键差异

项目	XT:400L（US6674510，2004）	NXT（US10241425，2019）
投影光栅	Elongate单方向 + 捕获孔	菱形单元（30×4μm两方向）
投影镜	全反射双远心	全反射式（进一步优化）
探测分光	Wollaston棱镜（有色散）	裂像棱镜光栅（无色散）
探测器	每spot 2路（O/E反相差分）	每spot 3路（三分段a/b/c比值消A/B）
抗工艺相关性主力	光学端：宽谱+全反射+转角	电学端：三分段比值+reference支路
Spot数	阵列思路已定，具体数未公开	9-spot标准化


------

8. 参考文献

1. Jasper J C M, Loopstra E R, Modderman T M, et al. Off-axis levelling in lithographic projection apparatus: US6674510[P]. 2004-01-06.

2. 齐月静等. 光刻调焦调平测量技术的研究进展[J]. 光学精密工程, 2022.

3. 孙生生等. 调焦调平传感器增益系数工艺相关性[J]. 光学学报, 2022, 42(2):0412002.

4. ASML. TWINSCAN XT:400L product page.

5. EP2228685 / US7751059. Lithographic apparatus and level sensor calibration method. ASML, 2010.


------

以上就是完整内容，直接复制保存为 .md 文件即可。
