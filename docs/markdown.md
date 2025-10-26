<h1>麦轮小车机器人1号</h1>  

项目代号：Collector  
总体目标：制作一台能自主收集并携带小球的四轮麦轮小车。  
日志组织：按功能板块展开，每板块按设计进度时间线从早→晚记录。时间格式统一为 `mm-dd HH:MM`。

<h2>
一、底盘运动功能（麦轮全向移动）

功能描述：采用 4 个 60 mm 麦轮＋直流编码电机，实现前进、横移、自旋、斜 45°漂移，保证能通过净距150mm的桥梁。
</h2>

1 几何与符号定义

1.1 车体坐标系（FRD 框架）
- 原点 O：四轮几何中心  
- +x：车头向前  
- +y：左侧  
- +z：向上  
- 旋转正方向：右手定则（逆时针为正）
---
1.2 轮子编号与轮子角度

|轮号|	位置|	轮子与轮毂夹角 α|	安装方向|	
|---|---|---|---|
|0|	左前| LF|	+45°|	向前-向外|	
|1|	右前| RF|	-45°|	向前-向内|	
|2|	左后| LB|	-45°|	向后-向外|	
|3|	右后| RB|	+45°|	向后-向内|	

> 符号约定：+45° = 从 x 轴逆时针转 45°

轮子只能沿自身轴线自由滚动 → 产生“斜向”速度分量。

---
2 单轮速度投影（核心公式）

对任意轮 i，轮子方向单位向量

rᵢ = [cosαᵢ, sinαᵢ]ᵀ

设车体中心速度 V = [vₓ, vᵧ, ω]ᵀ

轮心到中心向量 Lᵢ = [Lₓᵢ, Lᵧᵢ]ᵀ

则轮心速度

Vᵢ = [vₓ − ω·Lᵧᵢ, vᵧ + ω·Lₓᵢ]ᵀ

沿轮子方向的速度分量必须等于轮缘线速度 v_wheelᵢ · sign（sign=+1 向前转）

∴ 投影方程：

v_wheelᵢ = rᵢ · Vᵢ

= cosαᵢ·(vₓ − ω Lᵧᵢ) + sinαᵢ·(vᵧ + ω Lₓᵢ)

---

3 逆运动学（Vx, Vy, ω → 四轮转速）

把 4 个轮方程写成矩阵形式：

```
[v_wheel0]   [cosα0  sinα0  -cosα0·L_y0 + sinα0·L_x0]   [v_x]
[v_wheel1] = [cosα1  sinα1  -cosα1·L_y1 + sinα1·L_x1] · [v_y]
[v_wheel2]   [cosα2  sinα2  -cosα2·L_y2 + sinα2·L_x2]   [ω  ]
[v_wheel3]   [cosα3  sinα3  -cosα3·L_y3 + sinα3·L_x3]
```

代入 α 与几何量（单位 mm）：
- L = 轮距 120，W = 轴距 130  
- L_x = ±65，L_y = ±60

得到 4×3 矩阵 M：

```
M = 0.5 * [
 [ 1,  1, -(L+W)]      // LF
 [ 1, -1,  (L+W)]      // RF
 [ 1, -1, -(L+W)]      // LB
 [ 1,  1,  (L+W)]      // RB
]
```

> 系数 0.5 是为让矩阵逆归一化，避免浮点溢出。

于是

wheels = M · [vₓ, vᵧ, ω]ᵀ

---

4 正运动学（四轮转速 → Vx, Vy, ω）

用 Moore-Penrose 伪逆（3×4）：

```
[v_x]         [wheels0]
[v_y] = M⁺ · [wheels1]
[ω  ]         [wheels2]
              [wheels3]
```

M⁺ = (MᵀM)⁻¹Mᵀ  → 3×4 常数矩阵。

---

5 轮速 ↔ 电机 RPM ↔ PWM

|符号	|含义|	
|---|---|
|R	|轮半径 = 30 mm（60 mm 麦轮）|	
|gear	|减速比 = 120（官方 TT 马达）|	
|k	|电机 RPM 每单位 PWM（实测 ≈ 1.05 RPM/‰）|	

5.1. 需求线速度 v_wheel [m/s] → 电机 RPM

   RPM = v_wheel / (2πR) × 60 × gear

5.2. RPM → PWM ‰

   PWM = RPM / k

   限幅 [-1000, 1000] ‰（对应 L298N 满占空）

---


6 实测与调参步骤

1. 单轮开环：给恒定 PWM，测转速 → 拟合 `K`  
2. 直线行驶：指令 (0.5 m/s, 0, 0) → 观察是否跑偏 → 微调 4 轮 `K` 增益（±2 %）  
3. 横移 & 斜 45°：指令 (0, 0.5, 0) & (0.35, 0.35, 0) → 用摄像头测轨迹直线度  
4. 自旋：指令 (0, 0, 2 rad/s) → 用陀螺仪测 ω 误差 ≤ 5 %  
5. 闭环（可选）：加 MPU6050 → PID 修正 ω，提高抗撞性

---

7 遇到的问题及解决方法

|现象	|可能原因	|快速排查| 
|---|---|---| 	
|斜走跑偏|轮径不一致 / 轮子磨损	|卡尺测 4 轮直径，差 >0.5 mm 即换|	
|横移抖动|	轮子有间隙 → 空程|	重新锁紧轮毂，检查轴承	|
|自旋漂移|  矩阵系数未归一化	|确认 `0.5` 系数已乘|	
|电机温升|  堵转频繁 → 电流过大	|降低 max PWM 或加 5 ms 死区|	


8 学习小结
1.  “投影+叉乘” ：轮速 = 轮子方向 ·（平动 + 转动）  
2. 矩阵 `M` 与伪逆 `M⁺` 都是常数，离线算好直接乘 → 微秒级解算  
3. 实测关键是 轮径校准 与 闭环陀螺仪，其余按表调参即可  


<h2>二、收集与储存结构结构（建模部分）

功能描述:
前端铲板+主动滚筒刷把地面小球（17 mm 弹丸）卷入 175mm 宽、180 mm 高储存仓。
</h2>

开发历程  
- 10-01 21：00 头脑风暴 4 种方案：①利用前端铲斗铲起小球 ②利用机械臂进行夹取 ③利用滚筒结构将小球卷入收集仓 ④利用弹性绳网收集小球。后选 ③。  
- 10-03 22：00 完成fusion3D建模
- 10-04 20：00 进行尺寸调整，对滚筒结构进行改良。由于弹丸尺寸过小，原本的圆柱体壳下方直接挖一个长方形缺口的方式无法直接进行收集，于是在滚筒缺口处增添一个铲子，并在侧面预留出舵机的位置。
- 10-05 21：00 对收集仓的结构进行改良，增加了盖子使小车在上坡时小球不会溢出。
- 10-20 12：00 更换新底盘后，由于前端滚筒结构超出长度限度，重新进行结构设计，最后采纳机械臂加收集仓的设计。为保证前端机械臂在仅有两个舵机的控制下实现将小球夹取放入后端收集仓中，我们在舵机下方加装了一个圆筒装置，使得机械臂在夹取到小球之后，在抬起过程中依靠重力滚入收集仓中。
- 10-25 18：00 完成新结构的fusion3D建模
- 10-25 20：00 对尺寸细节进行打磨，并预留出螺丝孔位

<h2>三、舵机的功能实现<br>
舵机一号；完成机械臂在竖直平面内的转动  <br>
舵机二号：完成前端抓夹的闭合与开启
</h2>
1.引脚连接   <br>
v+  →  5v电源<br>
GND  →  MCU GND<br>
SIG  →  MVU PWM<br>
2. 时钟树配置
HSE 8 MHz → PLL ×9 → 72 MHz SYSCLK<br>
APB1 预分频 = /2 → TIM2CLK = 72 MHz × 2 = 72 MHz（TIM 在 APB1 ×2）<br>
TIM2 预分频 PSC = 71 → 计数时钟 = 1 MHz（1 µs 分辨率）<br>
ARR = 19999 → 周期 = 20 ms（标准 50 Hz 舵机频率）<br>

---

<h2>四、PS2连接与遥控</h2>

1.1 PS2 接收器引脚（官方 6-Pin 排针，面向缺口从左到右）

|引脚	|符号	|方向	|说明| STM32 引脚	|Arduino 引脚	|
|---|---|---|---|---|---|
|1	|DAT/DI	|输出|	手柄→MCU 数据	|PB12（SPI2_MISO）|	D12|	
|2	|CMD/DO	|输入	|MCU→手柄 命令	|PB13（SPI2_MOSI）|	D11|	
|3	|CS/SEL	|输入	|片选（低有效）|	PB14（GPIO）	|D10|	
|4	|VCC	|电源|	3.3-5 V|	5 V|	5 V|	
|5	|CLK	|输出	|时钟 |250 kHz|	PB15|（SPI2_SCK）|	D13|	
|6	|GND	|地	|0 V|	GND|	GND|	

---

2 通信协议与时序（软件 bit-bang）
- 时钟频率：250 kHz（周期 4 µs）
- 帧格式：9 Byte/帧，每 Byte 8 位，先 MSB
- 有效边沿：CLK 下降沿 读写数据
- CS 低电平 维持整个 9 Byte 周期，不是字节间拉低

2.1 一帧数据结构（常用模式 0x42）

|Byte	|含义|
|---|---|	
|0	|手柄→MCU 0x73（固定）|	
|1	|MCU→手柄 0x42（请求按键）|	
|2	|手柄→MODE 0x5A（正常）|	
|3	|按键低 8 位	|
|4	|按键高 8 位	|
|5	|左摇杆 X|	
|6	|左摇杆 Y|	
|7	|右摇杆 X|	
|8	|右摇杆 Y|	

---

3 底层驱动（STM32 HAL 版）

```c
// ps2.h
#define PS2_CLK_H() HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_SET)
#define PS2_CLK_L() HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_RESET)
#define PS2_CMD_H() HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_SET)
#define PS2_CMD_L() HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_RESET)
#define PS2_CS_L()  HAL_GPIO_WritePin(GPIOB, GPIO_PIN_14, GPIO_PIN_RESET)
#define PS2_CS_H()  HAL_GPIO_WritePin(GPIOB, GPIO_PIN_14, GPIO_PIN_SET)
#define PS2_DAT()   HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_12)

void PS2_Clk(void){ PS2_CLK_H(); delay_us(2); PS2_CLK_L(); delay_us(2); }
uint8_t PS2_SendByte(uint8_t tx){
    uint8_t rx = 0;
    for(uint8_t mask=0x80; mask; mask>>=1){
        if(tx & mask) PS2_CMD_H(); else PS2_CMD_L();
        PS2_Clk();
        if(PS2_DAT()) rx |= mask;
    }
    return rx;
}

void PS2_Read(uint8_t *buf){
    PS2_CS_L();
    buf[0] = PS2_SendByte(0x01); // 0x73
    buf[1] = PS2_SendByte(0x42); // 命令
    buf[2] = PS2_SendByte(0x00); // 0x5A
    for(uint8_t i=3; i<9; i++) buf[i] = PS2_SendByte(0x00);
    PS2_CS_H();
}
```

---

4 键值解析

```c
#define PSB_SELECT 0x0001
#define PSB_L3       0x0002
#define PSB_R3       0x0004
#define PSB_START    0x0008
#define PSB_UP       0x0010
#define PSB_RIGHT    0x0020
#define PSB_DOWN     0x0040
#define PSB_LEFT     0x0080
#define PSB_L2       0x0100
#define PSB_R2       0x0200
#define PSB_L1       0x0400
#define PSB_R1       0x0800
#define PSB_TRIANGLE 0x1000
#define PSB_CIRCLE   0x2000
#define PSB_CROSS    0x4000
#define PSB_SQUARE   0x8000

uint16_t PS2_Buttons(uint8_t *buf){
    return (~(buf[4]<<8 | buf[3])) & 0xFFFF;
}
```

---

5 摇杆死区 & 归一化

```c
int8_t PS2_Stick(uint8_t val){
    int16_t v = val - 128;      // 0-255 → -128~127
    if(abs(v) < 12) return 0;   // 12 死区
    return (int8_t)(v / 1.28f); // 映射到 -100~100
}
```

---

6 与麦轮底盘联动（完整 main.c 片段）

```c
int main(void){
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();
    MX_TIM3_PWM_Init();   // 4 路电机 PWM
    uint8_t rx[9];
    while(1){
        PS2_Read(rx);
        int8_t lx = PS2_Stick(rx[5]);  // 左摇杆 X
        int8_t ly = PS2_Stick(rx[6]);  // 左摇杆 Y
        int8_t rx_stick = PS2_Stick(rx[7]); // 右摇杆 X → 旋转
        // 逆运动学解算
        mecanumIK(ly*0.005f, -lx*0.005f, rx_stick*0.02f, rpm);
        rpmToPWM(rpm, pwm);
        setMotorPWM(pwm);
        HAL_Delay(20); // 50 Hz 刷新
    }
}
```

> 摇杆前推 = 小车前进，左手坐标系直观匹配。

---

9 遇到的问题及解决方案

|故障	|排查|	
|---|---|
|读出来全是 0xFF|	①接收器没 5 V ②DAT/CMD 线接反 ③CS 未拉低|	
|摇杆数值乱跳|	①电源波纹大 → 加 100 µF ②时钟线过长 → 缩短到 <10 cm	|
|方向相反|	逆运动学矩阵里把 `vx` 或 `vy` 取负即可|	

---

<h2>五、底盘的连接与组装</h2>  
考虑到小车的尺寸问题，在底盘的连接过程当中也要注意各个零件的排版布局，面包板过长，导致L298N从板下用螺丝钉固定时，面包板不能横着放，最终决定竖着放，控制在两边的轮子范围以内。同时焊接在马达的杜邦线总是容易脱落，在后续的小车制作过程中 一定要及时查看杜邦线的连接。考虑到STM32要连接多个零件，选择把STM32放在面包板上，便于和其他零件连接。由于许多零件都要连接电源，担心电源失真，决定把电源连接在面包板上，通过面包板与L298N连接，后将L298N与STM32连接。

---



<h1>麦轮小车机器人2号</h1>  
项目代号：Defender

总体目标：制作一台能进行防御的四轮麦轮小车。  
日志组织：按功能板块展开，每板块按设计进度时间线从早→晚记录。时间格式统一为 `mm-dd HH:MM`。

<h2>一、底盘的组装与功能实现，PS2连接</h2> 
同1号小车 

---
<h2>二、防御结构</h2>  

功能描述：前端放置一块挡板，使其既能够阻止对方1号小车进行小球收集，又能够将小球聚拢方便己方1号小车进行收集
开发日志：
- 10-02 12：00 完成fusion3D建模
- 10-20 13：00 重新调整部分尺寸数据

---

日志撰写人：张喆瑞（电控），江珊（硬件），梁言（机械）  
最后更新：10-25 14:00