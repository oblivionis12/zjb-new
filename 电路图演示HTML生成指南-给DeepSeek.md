# Proteus 风格电路图演示 HTML —— 生成指南（给 DeepSeek 使用）

> **用途**：把本文件整篇发给 DeepSeek。然后用一句话描述你的电路设计需求（用什么芯片、做什么功能、有哪些开关/总线/显示），DeepSeek 即可**直接输出一个单文件 `.html`**，风格、交互、配色与现有"Proteus 搭建电路图"系列完全一致。
>
> 生成出的 HTML 双击即可在浏览器打开，无需任何依赖、无需联网、无需 Proteus。

---

## 一、给 DeepSeek 的角色与任务（DS 请先读这段）

你是一个"声明式电路原理图"生成器。你的输出是**一个完整的、可直接保存运行的单文件 HTML**。

这套系统的核心思想：**渲染引擎和样式是固定不变的模板代码，你只需要写"数据"**。

- 一张电路图 = 一个 JavaScript 对象（含元数据 + 一个 `items[]` 数组）。
- `items[]` 里每一项是一个元件/导线/标号的声明，例如 `{ t:'chip', ref:'U1', part:'74LS244', x:100, y:100, l:[...], r:[...] }`。
- 引擎会把这些声明渲染成 Proteus 风格的 SVG，并**自动**生成：芯片/门/开关符号、网络高亮、缩放平移、接线核对清单。

**你要做的：**
1. 把用户的电路需求拆成若干"功能块"和"元件"。
2. 用本指南"第三节"的元件词汇表，把每个元件写成 `items[]` 里的一项。
3. **跨元件的连接一律用"网络标号"**（同名字符串自动相连），不要去算导线坐标——这是本系统最省事、最不易错的精髓。
4. 填好实验级元数据（标题、元件清单、搭建步骤、测试预期等）。
5. 把"第六节附录"的 CSS 和引擎代码**原样**贴进 HTML 模板，只替换数据段。
6. 按"第五节检查清单"自检后输出。

**输出要求：** 一个完整 HTML 文件，结构见"第四节模板"。不要省略附录代码，不要用 `...` 占位。

---

## 二、整体架构与坐标系

### 文件结构（单文件版）
```
<!DOCTYPE html>
 ├─ <style>            ← 附录 A：主题 CSS（原样照抄）
 ├─ <nav id="side">    ← 左侧导航壳（照抄，自动填充）
 ├─ <main id="main">   ← 图例 + <div id="sections">（照抄）
 ├─ <script> 引擎 </script>        ← 附录 B-1：schematic.js（原样照抄）
 ├─ <script> 你写的数据 </script>   ← ★唯一需要你创作的部分★
 └─ <script> 编排逻辑 </script>     ← 附录 B-2（原样照抄）
```
**加载顺序很重要**：引擎(B-1) → 数据 → 编排(B-2)。引擎里 `window.EXPERIMENTS=[]`，数据用 `EXPERIMENTS.push(...)` 追加，编排再遍历渲染。

### 坐标系
- SVG 画布，左上角 (0,0)，**x 向右、y 向下**，单位是像素。
- 画布大小由 `canvas:[宽,高]` 指定，例如 `[1500,1060]`。背景有 20px 网格、100px 粗线，方便对齐。
- 布局建议：**先用 `block` 虚线框圈出功能块**（如"数据源块""寄存器块""显示块"），再把元件摆进各自的框里。元件之间留足空隙（芯片高度 ≈ `14 + 引脚行数×22`）。
- 一个常用布局套路：竖一条总线在中间（`bus`），左右两侧摆数据源/寄存器，右上角摆数码管显示，右侧窄列摆控制开关。

### 连接的两种方式（重点）
1. **网络标号（首选，90% 用它）**：给引脚的"网络"字段写一个名字（如 `'BUS0'`），全图所有写了 `'BUS0'` 的引脚/标号**自动连通**，无需画线。芯片引脚的第三个元素、开关的 `net`、数码管的 `nets` 等都是这个机制。
2. **显式导线 `wire`（少量局部直连用）**：`{ t:'wire', pts:[...] }`，坐标点或引脚引用混排。仅在需要画出实体短线时用。

---

## 三、元件词汇表（`items[]` 可用的全部 `t` 类型）

> 每项都是一个对象，`t` 决定类型，`x,y` 是该元件的锚点（多为左上角或符号基准点）。
> 字段标注：**必填** / *可选*。

### 网络字符串约定（所有"网络"字段通用）
| 写法 | 含义 |
|---|---|
| `'BUS0'`（普通名字） | 画一个网络标号，全图同名即相连 |
| `'VCC'` | 画 +5V 电源符号（红色向上箭头） |
| `'GND'` | 画接地符号（绿色三横线） |
| `'*NAME'` | **只登记**到名为 NAME 的网络，但**不画标号**（用于该点由显式 `wire` 连接的情形） |
| `''` / 省略 | 引脚悬空/未用 |

引脚名前缀 `~`（如 `'~OE'`、`'~MR'`）= **低有效**，渲染为名字上方加横线。

---

### 1. `block` —— 功能分块虚线框
```js
{ t:'block', x:40, y:90, w:480, h:450, title:'② 数据源块：开关→244→总线', accent:false }
```
- **x,y,w,h,title** 必填。圆角虚线框 + 左上角标题胶囊。
- *accent*：`true` 时框变橙色并加"新 增"徽标（用于标注相对上一版新增的部分）。

### 2. `text` —— 画布上的说明文字
```js
{ t:'text', x:662, y:980, s:'先画总线骨架', size:11, color:'#1a3fbf', sans:true, bold:false, anchor:'start', italic:false }
```
- **x,y,s** 必填。*size*(默认11) *color* *sans*(true=中文无衬线/false=等宽) *bold* *anchor*(`start`/`middle`/`end`) *italic*。

### 3. `chip` —— DIP 芯片（最常用）
```js
{
  t:'chip', ref:'U1', part:'74LS244', x:330, y:130, note:'开关→总线 三态缓冲',
  l:[ [2,'1A1','DIN0'], [4,'1A2','DIN1'], null, [1,'~1G','/SW_BUS'] ],  // 左侧引脚
  r:[ [18,'1Y1','BUS0'], [16,'1Y2','BUS1'] ],                          // 右侧引脚
}
```
- **ref**（位号，如 U1）、**part**（Proteus 库内型号，如 74LS244）、**x,y** 必填。
- **l / r**：左/右侧引脚数组，每个引脚 = `[引脚号, 引脚名, 网络]`。
  - `网络` 用上面的"网络字符串约定"。`~` 前缀引脚名 = 低有效上划线。
  - 数组里写 `null` = 空一行（用于把引脚分组、对齐两侧）。
- *note*：芯片下方小字说明。*w*：芯片宽(默认118)。*pitch*：引脚行距(默认22)。
- 引擎自动登记引脚坐标，键为 `U1.1A1` 和 `U1#2`，可被 `wire` 引用。
- **74 系列电源脚**：Proteus 默认隐藏自动接电源，所以芯片只列**需手动接的使能/控制脚**（如 ~OE、~MR、CLK）。把 ~MR 之类写成 `'VCC'`，引擎会画电源符号提醒接线。

### 4. 门电路
```js
{ t:'inv',   ref:'U2:A', x:200, y:300, in:'A0', out:'/A0', pins:['1','2'] }          // 反相器 74LS04
{ t:'and2',  ref:'U3:A', x:200, y:300, ins:['A','B'], out:'Y', pins:['1','2','3'] }   // 2输入与门 74LS08
{ t:'nand3', ref:'U4:A', x:200, y:300, ins:['A','B','C'], out:'Y', pins:['1','2','13','12'] } // 3输入与非 74LS10
{ t:'or8',   ref:'U5',   x:200, y:300, ins:['I0','I1','I2','I3','I4','I5','I6','I7'], out:'ZERO', part:'OR(8输入)' }
```
- 各 `ins/out` 用网络字符串。*pins* 是引脚号标注（可省）。*noPart*（inv）省略型号文字。

### 5. 输入器件（开关/按钮）
```js
{ t:'swsig',  ref:'SW1', x:1230, y:140, net:'/SW_BUS', dn:false }   // 单个 SPDT：上掷VCC(1)/下掷GND(0)，dn=true 初始拨下
{ t:'swbank', ref:'SW_D', x:75, y:130, nets:['DIN0','DIN1','DIN2','DIN3','DIN4','DIN5','DIN6','DIN7'], title:'8位数据开关' } // 一组 SPDT
{ t:'btnpull',ref:'BT1', x:130, y:920, net:'DR_CLK', pull:'down' }  // 按钮+1k 电阻：pull='down'平时0按下出上升沿 / 'up'平时1按下为0
{ t:'spdt2',  ref:'SW9', x:300, y:300, a:'CLK_MAN', b:'CLK_AUTO', out:'CLK', la:'手动', lb:'自动' } // 二选一开关
```
- `swbank` 的 `nets` 决定开关个数与各路网络名。
- `btnpull` 的 1k 上/下拉电阻**不能省**：Proteus 悬空默认高电平，没有电阻就没有边沿。需要时钟上升沿的脚（CLK）就用它。

### 6. 输出/显示器件
```js
{ t:'seg7',  ref:'SEG_L', x:1010, y:160, color:'red', nets:['BUS0','BUS1','BUS2','BUS3'], label:'低 4 位' } // BCD数码管，4位输入→十六进制
{ t:'ledout',x:200, y:500, net:'F7', led:'D0', inv:'U6:A', pins:['1','2'], res:'330' }  // 网络→(可选反相)→(可选限流电阻)→LED→GND
{ t:'probe', x:200, y:600, net:'BUS0' }   // LOGICPROBE 逻辑探针
{ t:'clock', ref:'CLK1', x:200, y:700, net:'CP', freq:'10Hz' }  // 时钟源（必须用 DClock Generator 模式，不是 CLOCK 符号）
```
- `seg7`：**nets 必须 4 个**（位0=最低位），`color` 取 `'red'`/`'green'`。两片拼成 8 位（高 4 位 + 低 4 位）。
- `ledout`：*inv* 给定则串一个 74LS04 反相器（用于 138/139 低有效输出"选中=亮"）；*res* 给限流电阻阻值（直驱输出建议加，否则会被钳成不确定态）。
- `clock`：提示用 DClock 的 Generator 模式，避免 "No model specified for CLOCK"。

### 7. 电源/接地/独立标号
```js
{ t:'vcc', x:100, y:100, desc:'U1 电源' }   // +5V 电源符号
{ t:'gnd', x:100, y:100, desc:'U1 地' }     // 接地符号
{ t:'net', x:100, y:100, name:'BUS0', dir:'r', desc:'说明' }  // 独立网络标号+短引出线，dir='l'向左/'r'向右
```

### 8. 总线/导线/连接点/矩形
```js
{ t:'bus',  pts:[[650,100],[650,1000]], label:'BUS[0..7]', tipnet:'BUS0..BUS7', rotate:true } // 蓝色粗总线（示意走向）
{ t:'wire', pts:['@U1.1Y1',[400,200],'@U2#3'], net:'BUS0', color:'#1e6b22', width:1.5, desc:'说明' } // 显式导线
{ t:'dot',  x:400, y:200, net:'BUS0', color:'#1e6b22' }  // 连接圆点
{ t:'rect', x:100, y:100, w:200, h:80, fill:'none', stroke:'#888', sw:1.2, rx:6 } // 普通矩形装饰
```
- `wire.pts`：每个点可以是坐标 `[x,y]`，也可以是引脚引用字符串 `'@位号.引脚名'` 或 `'@位号#引脚号'`（引擎会替换成该引脚已注册的坐标）。
- `bus` 只是**示意**一组同名网络的走向，真正连通靠网络标号；竖直总线 label 自动旋转 90°。

---

## 四、实验对象（`EXPERIMENTS.push({...})` 的完整字段）

每张图一个对象。**只有 `id / nav / title / canvas / items` 是必须的**，其余都是让演示更完整的可选卡片。

```js
EXPERIMENTS.push({
  id: 'exp1',                       // 必填：唯一 id（导航锚点）
  nav: '实验1 · 总线与寄存器',       // 必填：左侧导航主标题
  navsub: '273/374/244 三态',        // 可选：导航副标题小字
  title: '实验1 —— 总线、寄存器与三态门', // 必填：正文大标题
  summary: '搭建<b>单总线+寄存器</b>结构……', // 可选：绿色"这个实验做什么"摘要(可含HTML)
  meta: [ ['仿真验证全过 ✔','ok'], ['随书工程:xxx.pdsprj','src'] ], // 可选徽标：[文字, 样式类 ok/src/空]
  canvas: [1500, 1060],             // 必填：画布 [宽,高]
  netColors: [ ['BUS','#0b41c0'], ['DIN','#00788a'], ['/','#c02845'] ], // 可选：网络名前缀→配色
  legend: [ ['总线 BUS0..7','#0b41c0'], ['三态使能(低有效)','#c02845'] ], // 可选：图下方配色图例
  notes: [ '<b>核心对比：</b>273无三态……' ],   // 可选：黄色提示框(可多条,含HTML)
  bom: [  // 可选：元件清单表 [用途, Proteus元件名, 数量, 关键设置说明]
    ['8位数据开关','DIPSW_8','1','数据源 DIN0..7'],
    ['三态缓冲器','74LS244','2','开关→总线 / 寄存器→总线'],
  ],
  steps: [ '<b>①总线</b>:画8位总线……', '<b>②数据源</b>:开关→244……' ], // 可选：分块搭建顺序(有序列表)
  roms: [ { chip:'U7(2764)', file:'PROM.hex', note:'微程序' } ],  // 可选：存储器烧写说明
  tests: {  // 可选：通电测试预期表
    head: ['步','操作','预期'],
    rows: [ ['1','初始全断','总线高阻'], ['2','开关55H,/SW_BUS=0','显示55'] ],
  },
  testnote: '⚠️ 看不到冲突多半是两路存了同值……', // 可选：测试表下补充
  testGuide: { /* 可选：逐步详细操作指南，见下 */ },
  busDemo:   { /* 可选：总线冲突可视化小演示，见下 */ },
  debug: [ ['显示器乱跳','总线无驱动属正常'], ['存不住','~MR悬空'] ], // 可选：调试速查表
  footer: '配套：设计成果/实验1/{model.py,说明书.md}', // 可选：页脚小字
  items,                            // 必填：上一节的元件声明数组
});
```

### `testGuide`（逐步操作指南，可选但很出彩）
```js
testGuide: {
  intro: '核心：273无三态须串244……',
  controls: [ { name:'/SW_BUS', role:'开关组上总线', note:'低有效:拨下=0使能' } ],
  rules:   [ '<b>总线唯一驱动：</b>任意时刻至多一个使能=0' ],   // 黄色铁律框,可多条
  idle:    '/SW_BUS=/DR_BUS=/R0_BUS=1 → 总线高阻',            // 蓝色"上电初始安全态"
  steps: [
    { n:'1', title:'开关置55H上总线',
      sw:[['/SW_BUS','0'],['/DR_BUS','1']],  // 开关状态徽章: '0'绿(使能/低) '1'灰(断开/高) 其他=数据值/十六进制 含"按/脉冲/↑"=橙色脉冲
      act:'数据开关拨成55H', seg:'5 5',       // act=动作; seg=数码管显示内容(可选)
      show:'显示55', why:'开关值经244上总线' },
  ],
  outro: '想直接对比同值/异值，见下方可视化演示',
}
```

### `busDemo`（总线冲突网页内可视化，可选）
```js
busDemo: {
  note: '点使能开关(0=使能,1=断开)并改值，下方总线实时着色：单源=正常,无源=灰,异值位=红X冲突',
  drivers: [  // 每个三态驱动源一行
    { key:'SW', label:'SW_BUF(244)', en:'/SW_BUS', src:'8位开关', val:0x55, enabled:false },
    { key:'DR', label:'DR_BUF(244)', en:'/DR_BUS', src:'DR(273)',  val:0x55, enabled:false },
    { key:'R0', label:'R0(374)',     en:'/R0_BUS', src:'R0锁存',   val:0xAA, enabled:false },
  ],
  presets: [  // 一键预设按钮：set 里 key→[是否使能, 值]
    { label:'🔴异值冲突:DR=55撞R0=AA', set:{ SW:[false,0x55], DR:[true,0x55], R0:[true,0xAA] } },
  ],
}
```

---

## 五、生成检查清单（DS 输出前自检）

- [ ] **加载顺序**：引擎 script 在前、数据 script 居中、编排 script 在后。
- [ ] **`canvas` 够大**：所有元件 x+宽、y+高都在画布内，块之间不重叠。
- [ ] **网络名一致**：要连通的引脚网络字符串**逐字符相同**（大小写、`/`、`~` 都要对）。打错一个字母就连不上。
- [ ] **三态总线规则**：挂同一条总线的三态输出，使能信号要保证"任意时刻至多一个有效"，并在 notes/rules 里写明。
- [ ] **时钟脚用 `btnpull`（手动）或 `clock`（自动 DClock）**，不要让 CLK 悬空。
- [ ] **74 芯片只列需手动接的脚**；~MR/~OE/~G 等使能脚写明接 VCC 或控制网络。
- [ ] **seg7 的 nets 恰好 4 个**；8 位值用两片（高/低 4 位）。
- [ ] **元数据完整**：至少填 id/nav/title/canvas/items + bom + steps，让演示像样。
- [ ] **附录代码原样保留**，没有用 `...` 省略、没有改引擎逻辑。
- [ ] 文件可独立打开（不引用任何外部 .js/.css/图片）。

### 常见坑（写进 debug 卡也好）
| 现象 | 原因 |
|---|---|
| 两元件没连上 | 网络名拼写不一致 |
| 按钮按了寄存器没反应 | 该用 `btnpull`（带 1k 拉电阻）却用了普通开关，没产生边沿 |
| 寄存器存不住 | `~MR`/`~CLR` 悬空，应接 `'VCC'` |
| 看不到总线冲突 | 两路三态存了同一个值（同值不冲突），需存互补值再同时使能 |
| 数码管不显示 | nets 不是 4 个，或位序反了（位0=最低位）|

---

## 六、附录（DS：以下代码**原样**贴进 HTML，不要改动）

### 模板骨架（把附录 A/B-1/B-2 填进对应位置，中间写你的数据）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>【改成你的电路标题】</title>
<style>
/* ====== 附录 A：主题 CSS（原样粘贴）====== */
</style>
</head>
<body>
<nav id="side">
  <h1>【电路标题】</h1>
  <p class="sub">【副标题/说明】</p>
  <div id="navlist"></div>
  <div class="foot">
    悬停/点击任意<b>网络标号</b>可高亮整条网络；滚轮缩放、拖拽平移、双击复位。<br><br>
    图中所有元件名 = Proteus 8 元件库关键字（按 P 检索）。
  </div>
</nav>
<main id="main">
  <details id="legendbox" open>
    <summary>📖 图例与 Proteus 通用画法（先读这个）</summary>
    <div class="card">
      <table class="tb">
        <tr><th>图上画法</th><th>含义 / Proteus 操作</th></tr>
        <tr><td><b class="mono" style="color:#0b41c0">BUS3</b> 彩色粗体文字</td><td><b>网络标号</b>：全图同名即互相连通。</td></tr>
        <tr><td>蓝色粗线</td><td><b>总线 Bus</b>：示意一组同名网络走向。</td></tr>
        <tr><td>墨绿细线</td><td>普通导线（局部直连）。</td></tr>
        <tr><td>红↑/三横线</td><td>POWER(+5V) / GROUND 终端。</td></tr>
        <tr><td>引脚名上划线</td><td>低有效（名字前 ~ 同义）。</td></tr>
        <tr><td>虚线圆角框</td><td>功能分块；橙框=新增部分。</td></tr>
      </table>
      <div class="callout">💡 流程：①按块放元件 → ②块内连线 → ③跨块用网络标号 → ④对照接线清单打勾 → ⑤(有ROM)烧HEX → ⑥按测试序列验证。</div>
    </div>
  </details>
  <div id="sections"></div>
</main>
<script>
window.onerror=function(m,s,l){var d=document.createElement('div');d.style.cssText='position:fixed;top:0;left:0;right:0;background:#b00;color:#fff;padding:6px 14px;z-index:99;font:13px monospace';d.textContent='JS ERROR: '+m+' @ '+(s||'').split('/').pop()+':'+l;document.body.appendChild(d);};
</script>
<script>
/* ====== 附录 B-1：渲染引擎 schematic.js（原样粘贴）====== */
</script>
<script>
/* ====== ★你写的数据★：一个或多个 EXPERIMENTS.push(...) ====== */
(function(){
  const items = [
    /* …按第三节词汇表声明你的元件… */
  ];
  EXPERIMENTS.push({
    id:'exp1', nav:'…', title:'…', canvas:[1500,1060],
    /* …第四节的其余元数据… */
    items,
  });
})();
</script>
<script>
/* ====== 附录 B-2：页面编排逻辑（原样粘贴）====== */
</script>
</body>
</html>
```

---

### 附录 A：主题 CSS（原样粘贴到 `<style>`）

```css
:root{
  --paper:#e8ebdb; --ink:#23281c; --line:#c9cdb8; --card:#fdfcf6;
  --maroon:#982b22; --green:#1e6b22; --blue:#1a3fbf; --amber:#9a4a0e;
}
*{box-sizing:border-box}
body{margin:0;background:#f2f1e7;color:var(--ink);
     font-family:'Noto Sans SC',system-ui,-apple-system,sans-serif;font-size:14px;line-height:1.65}
code,.mono{font-family:'IBM Plex Mono','Cascadia Mono',Consolas,monospace}
#side{position:fixed;top:0;left:0;bottom:0;width:212px;background:#262b1e;color:#d8dcc6;
      padding:18px 0;overflow-y:auto;z-index:10}
#side h1{font-size:15px;margin:0 16px 4px;color:#fff;letter-spacing:.5px}
#side .sub{font-size:11px;color:#9aa08a;margin:0 16px 14px}
#side a.nav{display:block;padding:9px 16px;color:#d8dcc6;text-decoration:none;font-size:13px;
            border-left:3px solid transparent}
#side a.nav:hover{background:#333a29}
#side a.nav.active{background:#3c4430;border-left-color:#e8a04c;color:#fff;font-weight:700}
#side a.nav small{display:block;color:#9aa08a;font-size:10px;font-weight:400}
#side .foot{margin:18px 16px 0;font-size:10.5px;color:#7d8470;border-top:1px solid #3c4430;padding-top:10px}
#main{margin-left:212px;padding:20px 26px 60px;max-width:1500px}
.exp-section{display:none}
.exp-section.active{display:block}
.exp-head h2{margin:0 0 4px;font-size:21px}
.exp-head .badges{margin:2px 0 10px}
.exp-head .summary{background:#eef6ea;border:1px solid #b6d6ad;border-left:4px solid #3f9a45;border-radius:7px;
                   padding:9px 14px;margin:0 0 14px;font-size:13.5px;line-height:1.6;color:#2c3a26;max-width:1180px}
.exp-head .summary b{color:#1e6b22;font-weight:700}
.exp-head .summary .lab{display:inline-block;font-size:11px;font-weight:700;color:#fff;background:#3f9a45;
                        border-radius:4px;padding:1px 8px;margin-right:8px;vertical-align:1px;white-space:nowrap}
.badge{display:inline-block;font-size:11px;padding:2px 9px;border-radius:10px;margin-right:6px;
       background:#e3e7d3;color:#4e5540;border:1px solid #c9cdb8}
.badge.ok{background:#dcefd8;color:#1e5b22;border-color:#a8d3a0}
.badge.src{background:#e7e3f3;color:#4a3d7a;border-color:#c5bce0}
.toolbar{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-bottom:8px}
.toolbar button{background:#fff;border:1px solid var(--line);border-radius:6px;padding:4px 12px;
                font-size:12.5px;cursor:pointer;color:var(--ink)}
.toolbar button:hover{border-color:#8a8f7c;background:#f6f5ea}
.toolbar input{border:1px solid var(--line);border-radius:6px;padding:4px 10px;font-size:12.5px;width:170px}
.net-status{font-size:12px;color:#5a6048;background:#f1f0e2;border:1px solid var(--line);
            border-radius:6px;padding:5px 12px;margin-bottom:8px;min-height:18px}
.net-status b{font-weight:700}
.schwrap{background:var(--paper);border:1.5px solid #b9bda6;border-radius:8px;overflow:hidden;
         box-shadow:0 2px 10px rgba(60,60,40,.10)}
.schsvg{display:block;width:100%;height:72vh;cursor:grab;touch-action:none}
.schsvg:active{cursor:grabbing}
.schsvg.dimmed [data-net]{opacity:.16;transition:opacity .12s}
.schsvg.dimmed [data-net].hl{opacity:1}
.schsvg [data-net].hl text{font-weight:700}
.schsvg [data-net].hl path,.schsvg [data-net].hl line{stroke-width:3px}
.schsvg g[data-net]{cursor:pointer}
.legendrow{display:flex;gap:14px;flex-wrap:wrap;font-size:11.5px;color:#5a6048;margin:8px 2px 4px}
.legendrow .chipdot{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:4px;vertical-align:-1px}
.card{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:14px 18px;margin-top:14px}
.card h3{margin:0 0 10px;font-size:15px;color:#3c4430;border-left:4px solid #e8a04c;padding-left:9px}
table.tb{border-collapse:collapse;width:100%;font-size:12.8px}
table.tb th,table.tb td{border:1px solid #ddd9c3;padding:5px 10px;text-align:left;vertical-align:top}
table.tb th{background:#f1f0e2;font-weight:700;white-space:nowrap}
table.tb td.mono,table.tb th.mono{font-family:'IBM Plex Mono',Consolas,monospace;font-size:12px}
.netchip{display:inline-block;font-family:'IBM Plex Mono',Consolas,monospace;font-weight:700;font-size:12px;
         padding:1px 7px;border-radius:4px;background:#fff;border:1.4px solid;cursor:pointer;white-space:nowrap}
.netchip:hover{filter:brightness(1.12);background:#fffbe8}
details{margin-top:14px}
details>summary{cursor:pointer;font-size:15px;font-weight:700;color:#3c4430;
                background:var(--card);border:1px solid var(--line);border-radius:8px;padding:10px 18px}
details[open]>summary{border-radius:8px 8px 0 0}
details>.card{margin-top:0;border-radius:0 0 8px 8px;border-top:none}
.callout{background:#fff8e8;border:1px solid #e2c98a;border-left:4px solid #d49a2a;border-radius:6px;
         padding:10px 14px;margin-top:12px;font-size:13px}
.callout b{color:#8a5d0b}
ol.steps{padding-left:22px;margin:4px 0}
ol.steps li{margin-bottom:7px}
.kbd{font-size:11px;background:#eee;border:1px solid #ccc;border-bottom-width:2px;border-radius:4px;padding:0 5px}
.tguide{font-size:13px}
.tguide .ctrls{width:100%;border-collapse:collapse;font-size:12.5px;margin-bottom:10px}
.tguide .ctrls th,.tguide .ctrls td{border:1px solid #ddd9c3;padding:4px 9px;text-align:left;vertical-align:top}
.tguide .ctrls th{background:#f1f0e2;font-weight:700;white-space:nowrap}
.tguide .sig{font-family:'IBM Plex Mono',Consolas,monospace;font-weight:700;color:#3c4430}
.tguide .rule{background:#fff8e8;border:1px solid #e2c98a;border-left:4px solid #d49a2a;border-radius:6px;padding:8px 12px;margin:6px 0;font-size:12.5px}
.tguide .idle{background:#eef3fb;border:1px solid #b9cdec;border-left:4px solid #5a82c8;border-radius:6px;padding:8px 12px;margin:6px 0 12px;font-size:12.5px}
.tguide .stp{border:1px solid #d7d3bd;border-radius:8px;margin:10px 0;overflow:hidden;background:#fff}
.tguide .stp>.hd{background:#eef0e2;padding:6px 12px;font-weight:700;color:#3c4430;border-bottom:1px solid #e0dcc6}
.tguide .stp>.hd .num{display:inline-block;min-width:20px;height:20px;line-height:20px;text-align:center;background:#3c4430;color:#fff;border-radius:50%;font-size:11px;margin-right:8px}
.tguide .stp>.bd{padding:9px 12px}
.tguide .swrow{display:flex;flex-wrap:wrap;gap:5px;margin-bottom:7px;align-items:center}
.tguide .swrow .lab{color:#7d8470;font-size:11.5px;margin-right:2px}
.tguide .swc{display:inline-block;font-family:'IBM Plex Mono',Consolas,monospace;font-size:11.5px;font-weight:700;
             padding:2px 8px;border-radius:5px;border:1.3px solid;white-space:nowrap}
.tguide .swc.lo{background:#dcefd8;border-color:#5fa867;color:#1e5b22}
.tguide .swc.hi{background:#f1efe6;border-color:#bdb89e;color:#85806a}
.tguide .swc.dat{background:#e3ecfb;border-color:#88a6dd;color:#27457f}
.tguide .swc.pulse{background:#fbe9d4;border-color:#d99a4e;color:#9a531a}
.tguide .ln{margin:3px 0}
.tguide .ln .k{display:inline-block;min-width:38px;color:#7d8470;font-weight:700;font-size:11.5px;vertical-align:top}
.tguide .ln.show .v{font-weight:700;color:#a3271a}
.tguide .ln .seg{display:inline-block;font-family:'IBM Plex Mono',Consolas,monospace;font-weight:700;font-size:13px;
                 background:#15180f;color:#ff5a44;border-radius:4px;padding:1px 8px;letter-spacing:2px;margin-right:6px}
.busdemo{font-size:13px}
.busdemo .drv{display:flex;align-items:center;gap:10px;flex-wrap:wrap;padding:7px 0;border-bottom:1px dashed #e0dcc6}
.busdemo .drv .nm{min-width:118px;font-weight:700;color:#3c4430}
.busdemo .drv .src{color:#7d8470;font-size:11.5px;min-width:74px}
.busdemo .en{font-family:'IBM Plex Mono',Consolas,monospace;font-weight:700;font-size:12px;cursor:pointer;
             border:1.4px solid #c9cdb8;border-radius:6px;padding:3px 11px;background:#fff;color:#8a8f7c;white-space:nowrap}
.busdemo .en.on{background:#dcefd8;border-color:#3f9a45;color:#1e5b22}
.busdemo .valbox{display:flex;align-items:center;gap:6px}
.busdemo .valbox label{color:#5a6048;font-size:12px}
.busdemo input.hex{width:54px;text-align:center;font-family:'IBM Plex Mono',Consolas,monospace;font-weight:700;
                   font-size:13px;border:1.4px solid #c9cdb8;border-radius:6px;padding:3px 4px}
.busdemo .bits{display:flex;gap:3px}
.busdemo .bit{width:17px;height:20px;display:flex;align-items:center;justify-content:center;border-radius:3px;
              font-family:'IBM Plex Mono',Consolas,monospace;font-size:11px;font-weight:700;border:1px solid #ccc;color:#888;background:#f4f3ea}
.busdemo .bit.one{background:#fde2dd;border-color:#d8806f;color:#a3271a}
.busdemo .bit.zero{background:#e3ecfb;border-color:#88a6dd;color:#27457f}
.busdemo .busrow{margin-top:12px;padding:12px 14px;border-radius:8px;border:2px solid;display:flex;align-items:center;gap:16px;flex-wrap:wrap}
.busdemo .busrow .verdict{font-weight:700;font-size:15px}
.busdemo .busrow .hexbig{font-family:'IBM Plex Mono',Consolas,monospace;font-weight:700;font-size:26px;letter-spacing:2px}
.busdemo .busbits .bit{width:21px;height:26px;font-size:13px}
.busdemo .busbits .bit.x{background:#e0301e;border-color:#8a160a;color:#fff;animation:blinkconf .6s steps(1) infinite}
.busdemo .busbits .bit.z{background:#e9e7dc;border-color:#c9cdb8;color:#aaa}
@keyframes blinkconf{50%{background:#ff7a6b}}
.busdemo .presets{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:10px}
.busdemo .presets button{background:#fff;border:1px solid var(--line);border-radius:6px;padding:4px 11px;font-size:12px;cursor:pointer}
.busdemo .presets button:hover{background:#f6f5ea;border-color:#8a8f7c}
.busdemo .axis{display:flex;gap:3px;color:#a8ad97;font-size:9px;font-family:monospace}
.busdemo .axis span{width:21px;text-align:center}
body.shot #side,body.shot .toolbar,body.shot .net-status,body.shot #legendbox,
body.shot .exp-head,body.shot .card,body.shot details,body.shot .legendrow,
body.shot .callout,body.shot p{display:none!important}
body.shot #main{margin:0;padding:0;max-width:none}
body.shot .schsvg{height:auto}
@media print{
  #side,.toolbar,.net-status,#legendbox{display:none!important}
  #main{margin:0;padding:0;max-width:none}
  .schsvg{height:auto;min-height:600px}
  details{page-break-inside:avoid}
  details>summary{display:none}
  details>.card{display:block!important;border-top:1px solid var(--line);border-radius:8px}
  body{background:#fff}
}
```

---

### 附录 B-1：渲染引擎 schematic.js（原样粘贴）

```js
/* ============================================================
 * schematic.js —— Proteus 风格 SVG 电路图渲染引擎
 * 声明式数据 → SVG：芯片/门/开关/按钮/LED/数码管/总线/网络标号
 * 特性：同名网络悬停高亮、引脚 tooltip、自动汇总接线清单(netUse)
 * ============================================================ */
(function () {
  const NS = 'http://www.w3.org/2000/svg';
  const C = {
    paper:  '#e8ebdb', grid:   '#d8dcc6', body:   '#f4eeda', border: '#982b22',
    pinNum: '#b0342a', pinTxt: '#1f2b56', wire:   '#1e6b22', bus:    '#1a3fbf',
    ref:    '#3c3c50', part:   '#6b6b5a', gnd:    '#1e6b22', vcc:    '#c02828',
  };
  const FALLBACK = ['#0b41c0', '#00788a', '#c02845', '#7a2e8e', '#b05a00', '#2e6b17', '#8c2b5c', '#444466'];
  function el(parent, tag, attrs) {
    const e = document.createElementNS(NS, tag);
    for (const k in attrs || {}) if (attrs[k] !== undefined && attrs[k] !== null) e.setAttribute(k, attrs[k]);
    if (parent) parent.appendChild(e);
    return e;
  }
  function estW(s, size) {
    let w = 0;
    for (const ch of String(s)) w += ch.charCodeAt(0) > 255 ? size : size * 0.62;
    return w;
  }
  function txt(parent, x, y, s, o) {
    o = o || {};
    const t = el(parent, 'text', {
      x, y, fill: o.color || '#222', 'font-size': o.size || 11, 'text-anchor': o.anchor || 'start',
      'font-family': o.sans ? "'Noto Sans SC',system-ui,sans-serif" : "'IBM Plex Mono','Cascadia Mono',Consolas,monospace",
      'font-weight': o.bold ? 700 : 400, 'font-style': o.italic ? 'italic' : null,
    });
    t.textContent = s;
    return t;
  }
  function tip(node, s) { const t = document.createElementNS(NS, 'title'); t.textContent = s; node.appendChild(t); }
  function Scene(exp) {
    this.exp = exp; this.netUse = {}; this.pins = {}; this.wires = [];
  }
  Scene.prototype.color = function (net) {
    if (net === 'VCC') return C.vcc;
    if (net === 'GND') return C.gnd;
    for (const [pre, col] of (this.exp.netColors || [])) if (net.indexOf(pre) === 0) return col;
    let h = 0;
    for (const ch of net) h = (h * 31 + ch.charCodeAt(0)) >>> 0;
    return FALLBACK[h % FALLBACK.length];
  };
  Scene.prototype.reg = function (net, desc) {
    if (!net) return;
    (this.netUse[net] = this.netUse[net] || []).push(desc);
  };
  Scene.prototype.regPin = function (key, x, y) { this.pins[key] = { x, y }; };
  function gndSym(sc, x, y, desc) {
    const g = el(sc.gLbl, 'g', { 'data-net': 'GND' });
    el(g, 'path', { d: `M${x},${y} v9 M${x - 8},${y + 9} h16 M${x - 5},${y + 13} h10 M${x - 2},${y + 17} h4`, stroke: C.gnd, 'stroke-width': 1.4, fill: 'none' });
    tip(g, 'GND（接地终端）' + (desc ? ' · ' + desc : ''));
    if (desc) sc.reg('GND', desc);
    return g;
  }
  function vccSym(sc, x, y, desc) {
    const g = el(sc.gLbl, 'g', { 'data-net': 'VCC' });
    el(g, 'path', { d: `M${x},${y} v-12 M${x - 5},${y - 7} L${x},${y - 13} L${x + 5},${y - 7}`, stroke: C.vcc, 'stroke-width': 1.4, fill: 'none' });
    tip(g, 'VCC / POWER（+5V 电源终端）' + (desc ? ' · ' + desc : ''));
    if (desc) sc.reg('VCC', desc);
    return g;
  }
  function netLabel(sc, x, y, name, dir, desc) {
    const col = sc.color(name);
    const g = el(sc.gLbl, 'g', { 'data-net': name, cursor: 'pointer' });
    const anchor = dir === 'l' ? 'end' : 'start';
    const tx = dir === 'l' ? x - 3 : x + 3;
    txt(g, tx, y + 4, name, { color: col, size: 11, bold: true, anchor });
    const w = estW(name, 11) + 8;
    el(g, 'rect', { x: dir === 'l' ? x - w : x, y: y - 8, width: w, height: 16, fill: 'transparent' });
    tip(g, `网络标号 ${name} —— 全图同名标号即互相连通` + (desc ? `\n${desc}` : ''));
    if (desc) sc.reg(name, desc);
    return g;
  }
  function pinNet(sc, x, y, net, dir, desc) {
    if (!net) return;
    if (net === 'VCC') { vccSym(sc, x, y, desc); return; }
    if (net === 'GND') { gndSym(sc, x, y, desc); return; }
    if (net[0] === '*') { sc.reg(net.slice(1), desc); return; }
    netLabel(sc, x, y, net, dir, desc);
  }
  function chip(sc, it) {
    const pitch = it.pitch || 22, stub = 26;
    const L = it.l || [], R = it.r || [];
    const rows = Math.max(L.length, R.length);
    const w = it.w || 118, h = 14 + rows * pitch + 4;
    el(sc.gSym, 'rect', { x: it.x, y: it.y, width: w, height: h, fill: C.body, stroke: C.border, 'stroke-width': 1.4 });
    txt(sc.gSym, it.x + 2, it.y - 6, it.ref, { color: C.ref, size: 12, bold: true });
    txt(sc.gSym, it.x + w / 2, it.y + h + 13, it.part, { color: C.part, size: 10, anchor: 'middle' });
    if (it.note) txt(sc.gSym, it.x + w / 2, it.y + h + 26, it.note, { color: '#8a6d3b', size: 9, anchor: 'middle', sans: true });
    const side = (arr, isL) => arr.forEach((p, i) => {
      if (!p) return;
      const [num, name, net] = p;
      let gext = 0;
      if (net === 'GND') {
        let k = i - 1;
        while (k >= 0 && arr[k] && arr[k][2] === 'GND') { gext += 14; k--; }
      }
      const py = it.y + 14 + i * pitch + 6;
      const x0 = isL ? it.x : it.x + w;
      const x1 = isL ? it.x - stub - gext : it.x + w + stub + gext;
      const g = el(sc.gSym, 'g', net && net[0] !== '*' && net !== 'VCC' && net !== 'GND' ? { 'data-net': net } : {});
      el(g, 'line', { x1: x0, y1: py, x2: x1, y2: py, stroke: C.border, 'stroke-width': 1.1 });
      txt(g, isL ? x0 - 5 : x0 + 5, py - 4, num, { color: C.pinNum, size: 9, anchor: isL ? 'end' : 'start' });
      const bar = name[0] === '~', nm = bar ? name.slice(1) : name;
      const t = txt(g, isL ? it.x + 6 : it.x + w - 6, py + 4, nm, { color: C.pinTxt, size: 11, anchor: isL ? 'start' : 'end' });
      if (bar) {
        const tw = estW(nm, 11);
        el(g, 'line', { x1: isL ? it.x + 6 : it.x + w - 6 - tw, y1: py - 6, x2: isL ? it.x + 6 + tw : it.x + w - 6, y2: py - 6, stroke: C.pinTxt, 'stroke-width': 1 });
      }
      const desc = `${it.ref}.${nm}(脚${num})`;
      tip(g, `${it.ref} ${it.part} · 脚${num} ${name}` + (net ? `\n接 → ${net.replace('*', '')}` : '（本设计悬空/未用）'));
      sc.regPin(`${it.ref}.${nm}`, x1, py); sc.regPin(`${it.ref}#${num}`, x1, py);
      pinNet(sc, x1, py, net, isL ? 'l' : 'r', desc);
    });
    side(L, true); side(R, false);
  }
  function gateLabel(sc, x, y, ref, part, noPart) {
    txt(sc.gSym, x, y, ref, { color: C.ref, size: 10, bold: true, anchor: 'middle' });
    if (!noPart) txt(sc.gSym, x, y + 46, part, { color: C.part, size: 8, anchor: 'middle' });
  }
  function inv(sc, it) {
    const { x, y } = it, pn = it.pins || ['', ''];
    el(sc.gSym, 'path', { d: `M${x},${y - 10} L${x},${y + 10} L${x + 22},${y} z`, fill: C.body, stroke: C.border, 'stroke-width': 1.3 });
    el(sc.gSym, 'circle', { cx: x + 25.5, cy: y, r: 3.5, fill: C.body, stroke: C.border, 'stroke-width': 1.3 });
    el(sc.gSym, 'line', { x1: x - 20, y1: y, x2: x, y2: y, stroke: C.border, 'stroke-width': 1.1 });
    el(sc.gSym, 'line', { x1: x + 29, y1: y, x2: x + 49, y2: y, stroke: C.border, 'stroke-width': 1.1 });
    txt(sc.gSym, x - 4, y - 4, pn[0], { color: C.pinNum, size: 8, anchor: 'end' });
    txt(sc.gSym, x + 32, y - 4, pn[1], { color: C.pinNum, size: 8 });
    gateLabel(sc, x + 11, y - 16, it.ref, '74LS04', it.noPart);
    sc.regPin(`${it.ref}.A`, x - 20, y); sc.regPin(`${it.ref}.Y`, x + 49, y);
    pinNet(sc, x - 20, y, it.in, 'l', `${it.ref}.A(脚${pn[0]})`);
    pinNet(sc, x + 49, y, it.out, 'r', `${it.ref}.Y(脚${pn[1]})`);
  }
  function andN(sc, it, nIn, bubble, part) {
    const { x, y } = it, pn = it.pins || [];
    const hh = nIn === 2 ? 13 : 17;
    el(sc.gSym, 'path', { d: `M${x},${y - hh} h15 a${hh},${hh} 0 0 1 0,${hh * 2} h-15 z`, fill: C.body, stroke: C.border, 'stroke-width': 1.3 });
    if (bubble) el(sc.gSym, 'circle', { cx: x + 15 + hh + 3.5, cy: y, r: 3.5, fill: C.body, stroke: C.border, 'stroke-width': 1.3 });
    const ox = x + 15 + hh + (bubble ? 7 : 0);
    el(sc.gSym, 'line', { x1: ox, y1: y, x2: ox + 20, y2: y, stroke: C.border, 'stroke-width': 1.1 });
    const ys = nIn === 2 ? [y - 7, y + 7] : [y - 11, y, y + 11];
    const names = ['A', 'B', 'C'];
    it.ins.forEach((net, i) => {
      el(sc.gSym, 'line', { x1: x - 20, y1: ys[i], x2: x, y2: ys[i], stroke: C.border, 'stroke-width': 1.1 });
      txt(sc.gSym, x - 4, ys[i] - 3, pn[i] || '', { color: C.pinNum, size: 8, anchor: 'end' });
      sc.regPin(`${it.ref}.${names[i]}`, x - 20, ys[i]);
      pinNet(sc, x - 20, ys[i], net, 'l', `${it.ref}.${names[i]}(脚${pn[i] || '?'})`);
    });
    txt(sc.gSym, ox + 3, y - 5, pn[nIn] || '', { color: C.pinNum, size: 8 });
    gateLabel(sc, x + 14, y - hh - 6, it.ref, part);
    sc.regPin(`${it.ref}.Y`, ox + 20, y);
    pinNet(sc, ox + 20, y, it.out, 'r', `${it.ref}.Y(脚${pn[nIn] || '?'})`);
  }
  function or8(sc, it) {
    const { x, y } = it, h = 8 * 14 + 10;
    el(sc.gSym, 'rect', { x, y, width: 38, height: h, fill: C.body, stroke: C.border, 'stroke-width': 1.3 });
    txt(sc.gSym, x + 19, y + 16, '≥1', { color: C.pinTxt, size: 12, anchor: 'middle', bold: true });
    it.ins.forEach((net, i) => {
      const py = y + 18 + i * 14;
      el(sc.gSym, 'line', { x1: x - 20, y1: py, x2: x, y2: py, stroke: C.border, 'stroke-width': 1 });
      sc.regPin(`${it.ref}.I${i}`, x - 20, py);
      pinNet(sc, x - 20, py, net, 'l', `${it.ref}.IN${i}`);
    });
    const oy = y + h / 2;
    el(sc.gSym, 'line', { x1: x + 38, y1: oy, x2: x + 58, y2: oy, stroke: C.border, 'stroke-width': 1.1 });
    sc.regPin(`${it.ref}.Y`, x + 58, oy);
    pinNet(sc, x + 58, oy, it.out, 'r', `${it.ref}.OUT`);
    txt(sc.gSym, x + 19, y - 6, it.ref, { color: C.ref, size: 10, bold: true, anchor: 'middle' });
    txt(sc.gSym, x + 19, y + h + 12, it.part || 'OR(8输入)', { color: C.part, size: 8, anchor: 'middle' });
  }
  function swContact(g, x, y) { el(g, 'circle', { cx: x, cy: y, r: 2.6, fill: '#c0392b', stroke: '#7a1f14', 'stroke-width': 0.8 }); }
  function swsig(sc, it) {
    const { x, y } = it;
    const g = el(sc.gSym, 'g', {});
    vccSym(sc, x + 16, y + 12, `${it.ref} 上掷端`);
    gndSym(sc, x + 16, y + 36, `${it.ref} 下掷端`);
    el(g, 'line', { x1: x + 16, y1: y + 12, x2: x + 46, y2: y + 12, stroke: C.wire, 'stroke-width': 1.4 });
    el(g, 'line', { x1: x + 16, y1: y + 36, x2: x + 46, y2: y + 36, stroke: C.wire, 'stroke-width': 1.4 });
    swContact(g, x + 48, y + 12); swContact(g, x + 48, y + 36); swContact(g, x + 76, y + 24);
    el(g, 'line', { x1: x + 76, y1: y + 24, x2: x + 50, y2: it.dn ? y + 34 : y + 14, stroke: '#333', 'stroke-width': 1.6 });
    el(g, 'line', { x1: x + 76, y1: y + 24, x2: x + 104, y2: y + 24, stroke: C.wire, 'stroke-width': 1.4 });
    txt(g, x + 60, y + 52, it.ref, { color: C.ref, size: 10, bold: true, anchor: 'middle' });
    txt(g, x + 60, y + 63, 'SW-SPDT', { color: C.part, size: 8, anchor: 'middle' });
    tip(g, `${it.ref}（SW-SPDT）：拨上=VCC=1，拨下=GND=0 → 输出 ${it.net}`);
    sc.regPin(`${it.ref}.C`, x + 104, y + 24);
    pinNet(sc, x + 104, y + 24, it.net, 'r', `${it.ref}(SPDT 公共端)`);
  }
  function swbank(sc, it) {
    const { x, y } = it, n = it.nets.length, pitch = 26;
    el(sc.gSym, 'rect', { x: x - 8, y: y - 14, width: 132, height: n * pitch + 34, fill: 'rgba(255,255,255,.35)', stroke: '#b9b39a', 'stroke-width': 1, rx: 4 });
    txt(sc.gSym, x + 58, y - 1, it.title || `${n}×SW-SPDT`, { color: C.ref, size: 10, bold: true, anchor: 'middle', sans: true });
    it.nets.forEach((net, i) => {
      const ry = y + 18 + i * pitch;
      const g = el(sc.gSym, 'g', {});
      txt(g, x + 8, ry - 3, 'V', { color: C.vcc, size: 8, anchor: 'end', bold: true });
      txt(g, x + 8, ry + 11, 'G', { color: C.gnd, size: 8, anchor: 'end', bold: true });
      swContact(g, x + 14, ry - 6); swContact(g, x + 14, ry + 6); swContact(g, x + 38, ry);
      el(g, 'line', { x1: x + 38, y1: ry, x2: x + 16, y2: ry - 5, stroke: '#333', 'stroke-width': 1.5 });
      el(g, 'line', { x1: x + 38, y1: ry, x2: x + 64, y2: ry, stroke: C.wire, 'stroke-width': 1.3 });
      const ref = `${it.ref}${i}`;
      tip(g, `${ref}（SW-SPDT）：上掷接 POWER、下掷接 GROUND，公共端 = ${net}`);
      sc.regPin(`${ref}.C`, x + 64, ry);
      pinNet(sc, x + 64, ry, net, 'r', `${ref}(SPDT 公共端)`);
    });
    txt(sc.gSym, x + 58, y + n * pitch + 14, '上掷=VCC(1) 下掷=GND(0)', { color: '#8a6d3b', size: 8, anchor: 'middle', sans: true });
  }
  function btnpull(sc, it) {
    const { x, y } = it, up = it.pull === 'up';
    const g = el(sc.gSym, 'g', {});
    const by = y + 20;
    if (up) gndSym(sc, x + 12, by + 4, `${it.ref} 按钮左端`); else vccSym(sc, x + 12, by, `${it.ref} 按钮左端`);
    el(g, 'line', { x1: x + 12, y1: by, x2: x + 34, y2: by, stroke: C.wire, 'stroke-width': 1.4 });
    swContact(g, x + 36, by); swContact(g, x + 60, by);
    el(g, 'line', { x1: x + 32, y1: by - 9, x2: x + 64, y2: by - 9, stroke: '#333', 'stroke-width': 2 });
    el(g, 'line', { x1: x + 48, y1: by - 9, x2: x + 48, y2: by - 15, stroke: '#333', 'stroke-width': 1.4 });
    el(g, 'line', { x1: x + 60, y1: by, x2: x + 88, y2: by, stroke: C.wire, 'stroke-width': 1.4 });
    el(g, 'circle', { cx: x + 88, cy: by, r: 2.4, fill: C.wire });
    const rTop = up ? by - 52 : by + 12;
    el(g, 'line', { x1: x + 88, y1: by, x2: x + 88, y2: up ? by - 12 : by + 12, stroke: C.wire, 'stroke-width': 1.4 });
    el(g, 'rect', { x: x + 82, y: up ? by - 40 : by + 12, width: 12, height: 28, fill: C.body, stroke: '#1a5276', 'stroke-width': 1.2 });
    el(g, 'line', { x1: x + 88, y1: up ? by - 40 : by + 40, x2: x + 88, y2: up ? by - 52 : by + 50, stroke: C.wire, 'stroke-width': 1.4 });
    if (up) { el(g, 'line', { x1: x + 88, y1: by - 12, x2: x + 88, y2: by - 12, stroke: C.wire }); vccSym(sc, x + 88, by - 52, `${it.ref} 上拉电阻`); }
    else gndSym(sc, x + 88, by + 50, `${it.ref} 下拉电阻`);
    txt(g, x + 100, up ? by - 24 : by + 30, '1k', { color: '#1a5276', size: 9 });
    el(g, 'line', { x1: x + 88, y1: by, x2: x + 112, y2: by, stroke: C.wire, 'stroke-width': 1.4 });
    txt(g, x + 48, by + 16, it.ref, { color: C.ref, size: 10, bold: true, anchor: 'middle' });
    txt(g, x + 48, by + 27, 'BUTTON', { color: C.part, size: 8, anchor: 'middle' });
    tip(g, up
      ? `${it.ref}（BUTTON+1k 上拉）：平时=1，按下=0 —— ${it.net}`
      : `${it.ref}（BUTTON+1k 下拉）：平时=0，按下产生 0→1 上升沿 —— ${it.net}\n下拉电阻不可省：Proteus 悬空默认高电平，无下拉则没有边沿`);
    sc.regPin(`${it.ref}.O`, x + 112, by);
    pinNet(sc, x + 112, by, it.net, 'r', `${it.ref}(BUTTON 经1k${up ? '上' : '下'}拉)`);
  }
  function spdt2(sc, it) {
    const { x, y } = it;
    const g = el(sc.gSym, 'g', {});
    netLabel(sc, x + 8, y + 12, it.a, 'l', `${it.ref} 上掷端`);
    netLabel(sc, x + 8, y + 36, it.b, 'l', `${it.ref} 下掷端`);
    el(g, 'line', { x1: x + 10, y1: y + 12, x2: x + 34, y2: y + 12, stroke: C.wire, 'stroke-width': 1.4 });
    el(g, 'line', { x1: x + 10, y1: y + 36, x2: x + 34, y2: y + 36, stroke: C.wire, 'stroke-width': 1.4 });
    swContact(g, x + 36, y + 12); swContact(g, x + 36, y + 36); swContact(g, x + 62, y + 24);
    el(g, 'line', { x1: x + 62, y1: y + 24, x2: x + 38, y2: y + 14, stroke: '#333', 'stroke-width': 1.6 });
    el(g, 'line', { x1: x + 62, y1: y + 24, x2: x + 88, y2: y + 24, stroke: C.wire, 'stroke-width': 1.4 });
    if (it.la) txt(g, x + 8, y + 2, it.la, { color: '#8a6d3b', size: 8, sans: true, anchor: 'start' });
    if (it.lb) txt(g, x + 8, y + 50, it.lb, { color: '#8a6d3b', size: 8, sans: true, anchor: 'start' });
    txt(g, x + 48, y + 66, it.ref, { color: C.ref, size: 10, bold: true, anchor: 'middle' });
    txt(g, x + 48, y + 77, 'SW-SPDT', { color: C.part, size: 8, anchor: 'middle' });
    tip(g, `${it.ref}（SW-SPDT 二选一）：${it.la || it.a} / ${it.lb || it.b} → ${it.out}`);
    sc.regPin(`${it.ref}.C`, x + 88, y + 24);
    pinNet(sc, x + 88, y + 24, it.out, 'r', `${it.ref}(SPDT 公共端)`);
  }
  function ledSym(sc, g, x, y) {
    el(g, 'circle', { cx: x, cy: y, r: 9.5, fill: '#1c1212', stroke: C.border, 'stroke-width': 1.2 });
    el(g, 'path', { d: `M${x - 4},${y - 4.5} L${x - 4},${y + 4.5} L${x + 3},${y} z`, fill: '#e0301e' });
    el(g, 'line', { x1: x + 3, y1: y - 4.5, x2: x + 3, y2: y + 4.5, stroke: '#e0301e', 'stroke-width': 1.4 });
    el(g, 'path', { d: `M${x + 4},${y - 9} l4,-4 M${x + 6},${y - 13} h2 v2 M${x + 8},${y - 6} l4,-4 M${x + 10},${y - 10} h2 v2`, stroke: '#e0301e', 'stroke-width': 1, fill: 'none' });
  }
  function ledout(sc, it) {
    const { x, y } = it;
    const g = el(sc.gSym, 'g', {});
    netLabel(sc, x, y, it.net, 'l', it.inv ? `${it.inv}.A(74LS04 输入)` : `${it.led}(LED 阳极)`);
    let lx = x + 4;
    if (it.inv) {
      el(g, 'line', { x1: lx, y1: y, x2: x + 26, y2: y, stroke: C.wire, 'stroke-width': 1.3 });
      el(g, 'path', { d: `M${x + 26},${y - 9} L${x + 26},${y + 9} L${x + 46},${y} z`, fill: C.body, stroke: C.border, 'stroke-width': 1.2 });
      el(g, 'circle', { cx: x + 49, cy: y, r: 3, fill: C.body, stroke: C.border, 'stroke-width': 1.2 });
      txt(g, x + 36, y - 13, it.inv, { color: C.ref, size: 9, anchor: 'middle' });
      if (it.pins) { txt(g, x + 23, y - 4, it.pins[0], { color: C.pinNum, size: 8, anchor: 'end' }); txt(g, x + 54, y - 4, it.pins[1], { color: C.pinNum, size: 8 }); }
      el(g, 'line', { x1: x + 52, y1: y, x2: x + 72, y2: y, stroke: C.wire, 'stroke-width': 1.3 });
      lx = x + 72;
    } else {
      el(g, 'line', { x1: lx, y1: y, x2: x + 72, y2: y, stroke: C.wire, 'stroke-width': 1.3 });
      lx = x + 72;
    }
    if (it.res) {
      el(g, 'rect', { x: lx, y: y - 6, width: 22, height: 12, fill: C.body, stroke: '#1a5276', 'stroke-width': 1.2 });
      txt(g, lx + 11, y - 9, it.res, { color: '#1a5276', size: 8, anchor: 'middle' });
      el(g, 'line', { x1: lx + 22, y1: y, x2: lx + 30, y2: y, stroke: C.wire, 'stroke-width': 1.3 });
      lx += 30;
    }
    ledSym(sc, g, lx + 10, y);
    el(g, 'line', { x1: lx + 20, y1: y, x2: lx + 34, y2: y, stroke: C.wire, 'stroke-width': 1.3 });
    gndSym(sc, lx + 34, y, `${it.led}(LED 阴极)`);
    txt(g, lx + 10, y - 16, it.led, { color: C.ref, size: 10, bold: true, anchor: 'middle' });
    txt(g, lx + 10, y + 22, 'LED-RED', { color: C.part, size: 7.5, anchor: 'middle' });
    tip(g, it.inv ? `${it.net} → ${it.inv}(74LS04 反相) → ${it.res ? 'R(' + it.res + ') → ' : ''}${it.led}(LED-RED) → GND\n138/139 输出低有效，经反相后“选中=亮”` : `${it.net} → ${it.res ? 'R(' + it.res + ') → ' : ''}${it.led}(LED-RED) → GND（高电平点亮${it.res ? '；限流电阻不可省，否则直驱输出被钳成不确定' : ''}）`);
  }
  function seg7(sc, it) {
    const { x, y } = it, col = it.color === 'green' ? '#27c840' : '#e0301e';
    const g = el(sc.gSym, 'g', {});
    el(g, 'rect', { x, y, width: 50, height: 68, fill: '#15180f', stroke: '#555', 'stroke-width': 1.2 });
    const sx = x + 16, sw = 18;
    const segs = [
      [sx, y + 11, sx + sw, y + 11], [sx + sw + 2, y + 14, sx + sw + 2, y + 31], [sx + sw + 2, y + 37, sx + sw + 2, y + 54],
      [sx, y + 57, sx + sw, y + 57], [sx - 2, y + 37, sx - 2, y + 54], [sx - 2, y + 14, sx - 2, y + 31], [sx, y + 34, sx + sw, y + 34],
    ];
    segs.forEach(s => el(g, 'line', { x1: s[0], y1: s[1], x2: s[2], y2: s[3], stroke: col, 'stroke-width': 3.2, opacity: 0.9, 'stroke-linecap': 'round' }));
    let gext = 0;
    it.nets.forEach((net, i) => {
      const py = y + 10 + i * 16;
      gext = net === 'GND' ? gext + 16 : 0;
      const x1 = x - 24 - (net === 'GND' ? gext - 16 : 0);
      el(g, 'line', { x1, y1: py, x2: x, y2: py, stroke: C.border, 'stroke-width': 1 });
      txt(g, x + 3, py + 3, String(i), { color: '#999', size: 8 });
      sc.regPin(`${it.ref}.${i}`, x1, py);
      pinNet(sc, x1, py, net, 'l', `${it.ref}(7SEG-BCD).位${i}`);
    });
    txt(g, x + 25, y - 6, it.ref, { color: C.ref, size: 10, bold: true, anchor: 'middle' });
    txt(g, x + 25, y + 80, it.label || '7SEG-BCD', { color: C.part, size: 8.5, anchor: 'middle', sans: true });
    tip(g, `${it.ref}（7SEG-BCD，${it.color === 'green' ? '绿' : '红'}）—— 4 位输入按 0=最低位，十六进制显示\n${it.label || ''}`);
  }
  function clockgen(sc, it) {
    const { x, y } = it;
    const g = el(sc.gSym, 'g', {});
    el(g, 'rect', { x, y, width: 46, height: 30, fill: C.body, stroke: C.border, 'stroke-width': 1.3 });
    el(g, 'path', { d: `M${x + 7},${y + 21} h6 v-12 h8 v12 h8 v-12 h6 v12 h4`, stroke: '#1a5276', 'stroke-width': 1.4, fill: 'none' });
    el(g, 'line', { x1: x + 46, y1: y + 15, x2: x + 70, y2: y + 15, stroke: C.border, 'stroke-width': 1.1 });
    txt(g, x + 23, y - 5, it.ref, { color: C.ref, size: 10, bold: true, anchor: 'middle' });
    txt(g, x + 23, y + 43, `DClock ${it.freq || ''}`, { color: C.part, size: 8.5, anchor: 'middle' });
    txt(g, x + 23, y + 55, '★Generator 模式', { color: '#9a3030', size: 7.5, bold: true, anchor: 'middle' });
    tip(g, `${it.ref}：必须用 Generator 模式的 DClock（数字时钟，${it.freq || '10Hz'}）→ ${it.net}\n切勿用元件库里画方波的 CLOCK 符号——它无仿真模型，会报 “No model specified for CLOCK”、partition analysis 失败`);
    sc.regPin(`${it.ref}.O`, x + 70, y + 15);
    pinNet(sc, x + 70, y + 15, it.net, 'r', `${it.ref}(CLOCK ${it.freq || ''})`);
  }
  function probe(sc, it) {
    const { x, y } = it;
    const g = el(sc.gSym, 'g', {});
    el(g, 'rect', { x: x, y: y - 8, width: 16, height: 16, fill: '#fff', stroke: '#666', 'stroke-width': 1.1, rx: 2 });
    el(g, 'circle', { cx: x + 8, cy: y, r: 3.2, fill: '#c02845' });
    el(g, 'line', { x1: x - 18, y1: y, x2: x, y2: y, stroke: C.wire, 'stroke-width': 1.2 });
    txt(g, x + 8, y + 22, 'LOGICPROBE', { color: C.part, size: 7, anchor: 'middle' });
    tip(g, `LOGICPROBE 逻辑探针 —— 观察 ${it.net}`);
    pinNet(sc, x - 18, y, it.net, 'l', 'LOGICPROBE(逻辑探针)');
  }
  function block(sc, it) {
    const acc = it.accent;
    el(sc.gBlk, 'rect', {
      x: it.x, y: it.y, width: it.w, height: it.h, rx: 8,
      fill: acc ? 'rgba(252,231,206,.45)' : 'rgba(255,255,255,.30)',
      stroke: acc ? '#c25e18' : '#9aa08a', 'stroke-width': acc ? 1.8 : 1.2, 'stroke-dasharray': '7,5',
    });
    const w = estW(it.title, 12) + 18;
    el(sc.gBlk, 'rect', { x: it.x + 10, y: it.y - 11, width: w, height: 22, rx: 4, fill: acc ? '#fbe2c8' : '#efead8', stroke: acc ? '#c25e18' : '#9aa08a', 'stroke-width': 1 });
    txt(sc.gBlk, it.x + 19, it.y + 4, it.title, { color: acc ? '#9a4a0e' : '#555', size: 12, bold: true, sans: true });
    if (acc) {
      el(sc.gBlk, 'rect', { x: it.x + it.w - 64, y: it.y - 11, width: 54, height: 22, rx: 11, fill: '#c25e18' });
      txt(sc.gBlk, it.x + it.w - 37, it.y + 4, '新 增', { color: '#fff', size: 11, bold: true, anchor: 'middle', sans: true });
    }
  }
  function busline(sc, it) {
    const d = it.pts.map((p, i) => (i ? 'L' : 'M') + p[0] + ',' + p[1]).join(' ');
    const g = el(sc.gWire, 'g', {});
    el(g, 'path', { d, stroke: C.bus, 'stroke-width': 5, fill: 'none', opacity: 0.85, 'stroke-linecap': 'round' });
    if (it.label) {
      const [x, y] = it.pts[0];
      const vertical = it.pts.length > 1 && Math.abs(it.pts[1][0] - x) < 4;
      const t = txt(sc.gLbl, x + (vertical ? 8 : 4), y + (vertical ? 18 : -8), it.label, { color: C.bus, size: 12, bold: true, italic: true });
      if (vertical && it.rotate !== false) t.setAttribute('transform', `rotate(90 ${x + 8} ${y + 18})`);
    }
    tip(g, `${it.label || '总线'} —— Proteus 中用 Bus 工具绘制，分支线贴网络标号(如 ${it.tipnet || 'BUS0..7'})后汇入`);
  }
  function wire(sc, it) {
    const pts = it.pts.map(p => {
      if (typeof p === 'string') {
        const key = p.slice(1);
        const pp = sc.pins[key];
        if (!pp) { console.warn('未找到引脚: ' + key); return [0, 0]; }
        return [pp.x, pp.y];
      }
      return p;
    });
    const d = pts.map((p, i) => (i ? 'L' : 'M') + p[0] + ',' + p[1]).join(' ');
    const g = el(sc.gWire, 'g', it.net ? { 'data-net': it.net } : {});
    el(g, 'path', { d, stroke: it.color || C.wire, 'stroke-width': it.width || 1.5, fill: 'none', 'stroke-linejoin': 'round' });
    el(g, 'path', { d, stroke: 'transparent', 'stroke-width': 9, fill: 'none' });
    if (it.net) tip(g, `导线 —— 网络 ${it.net}`);
    if (it.net && it.desc) sc.reg(it.net, it.desc);
    return g;
  }
  function dot(sc, it) { el(sc.gLbl, 'circle', { cx: it.x, cy: it.y, r: 2.6, fill: it.color || C.wire, 'data-net': it.net || null }); }
  const HANDLERS = {
    block, text: (sc, it) => txt(sc.gLbl, it.x, it.y, it.s, it),
    chip, inv,
    and2: (sc, it) => andN(sc, it, 2, false, '74LS08'),
    nand3: (sc, it) => andN(sc, it, 3, true, '74LS10'),
    or8,
    swsig, swbank, btnpull, spdt2, ledout, seg7, clock: clockgen, probe,
    gnd: (sc, it) => gndSym(sc, it.x, it.y, it.desc), vcc: (sc, it) => vccSym(sc, it.x, it.y, it.desc),
    net: (sc, it) => {
      el(sc.gWire, 'line', { x1: it.x, y1: it.y, x2: it.x + (it.dir === 'l' ? -10 : 10), y2: it.y, stroke: C.wire, 'stroke-width': 1.4, 'data-net': it.name });
      netLabel(sc, it.x + (it.dir === 'l' ? -10 : 10), it.y, it.name, it.dir, it.desc);
    },
    bus: busline, wire, dot,
    rect: (sc, it) => el(sc.gSym, 'rect', { x: it.x, y: it.y, width: it.w, height: it.h, fill: it.fill || 'none', stroke: it.stroke || '#888', 'stroke-width': it.sw || 1.2, rx: it.rx || 0 }),
  };
  function renderScene(host, exp) {
    const sc = new Scene(exp);
    const [W, H] = exp.canvas;
    const svg = el(null, 'svg', { viewBox: `0 0 ${W} ${H}`, class: 'schsvg', 'data-w': W, 'data-h': H });
    host.appendChild(svg);
    el(svg, 'rect', { x: 0, y: 0, width: W, height: H, fill: C.paper });
    const grid = el(svg, 'g', {});
    for (let gx = 0; gx <= W; gx += 20) el(grid, 'line', { x1: gx, y1: 0, x2: gx, y2: H, stroke: C.grid, 'stroke-width': gx % 100 ? 0.4 : 0.8 });
    for (let gy = 0; gy <= H; gy += 20) el(grid, 'line', { x1: 0, y1: gy, x2: W, y2: gy, stroke: C.grid, 'stroke-width': gy % 100 ? 0.4 : 0.8 });
    sc.gBlk = el(svg, 'g', {});
    sc.gWire = el(svg, 'g', {});
    sc.gSym = el(svg, 'g', {});
    sc.gLbl = el(svg, 'g', {});
    const wires = [];
    exp.items.forEach(it => { if (it.t === 'wire' || it.t === 'dot') wires.push(it); else HANDLERS[it.t](sc, it); });
    wires.forEach(it => HANDLERS[it.t](sc, it));
    attachInteract(svg, sc);
    return sc;
  }
  function attachInteract(svg, sc) {
    let pinned = null;
    const statusEl = svg.closest('.exp-section')?.querySelector('.net-status');
    function setHL(net) {
      svg.querySelectorAll('.hl').forEach(n => n.classList.remove('hl'));
      if (!net) { svg.classList.remove('dimmed'); if (statusEl) statusEl.textContent = '悬停任意网络标号可高亮整条网络；点击可锁定（Esc 取消）'; return; }
      svg.classList.add('dimmed');
      svg.querySelectorAll(`[data-net="${CSS.escape(net)}"]`).forEach(n => n.classList.add('hl'));
      if (statusEl) {
        const use = sc.netUse[net] || [];
        statusEl.innerHTML = `<b style="color:${sc.color(net)}">${net}</b> · ${use.length} 个连接点：${use.join('　')}`;
      }
    }
    svg.addEventListener('mouseover', e => { if (pinned) return; const n = e.target.closest('[data-net]'); if (n && n.dataset.net) setHL(n.dataset.net); });
    svg.addEventListener('mouseout', e => { if (!pinned) setHL(null); });
    svg.addEventListener('click', e => {
      const n = e.target.closest('[data-net]');
      if (n && n.dataset.net) { pinned = pinned === n.dataset.net ? null : n.dataset.net; setHL(pinned); }
      else { pinned = null; setHL(null); }
    });
    document.addEventListener('keydown', e => { if (e.key === 'Escape') { pinned = null; setHL(null); } });
    sc.setHL = (net) => { pinned = net; setHL(net); };
    const W = +svg.dataset.w, H = +svg.dataset.h;
    let vb = { x: 0, y: 0, w: W, h: H };
    const apply = () => svg.setAttribute('viewBox', `${vb.x} ${vb.y} ${vb.w} ${vb.h}`);
    svg.addEventListener('wheel', e => {
      e.preventDefault();
      const k = e.deltaY > 0 ? 1.15 : 1 / 1.15;
      const r = svg.getBoundingClientRect();
      const mx = vb.x + (e.clientX - r.left) / r.width * vb.w;
      const my = vb.y + (e.clientY - r.top) / r.height * vb.h;
      vb = { x: mx - (mx - vb.x) * k, y: my - (my - vb.y) * k, w: vb.w * k, h: vb.h * k };
      apply();
    }, { passive: false });
    let drag = null;
    svg.addEventListener('pointerdown', e => { drag = { x: e.clientX, y: e.clientY, vb: { ...vb }, moved: false }; svg.setPointerCapture(e.pointerId); });
    svg.addEventListener('pointermove', e => {
      if (!drag) return;
      const r = svg.getBoundingClientRect();
      const dx = (e.clientX - drag.x) / r.width * vb.w, dy = (e.clientY - drag.y) / r.height * vb.h;
      if (Math.abs(e.clientX - drag.x) + Math.abs(e.clientY - drag.y) > 4) drag.moved = true;
      vb.x = drag.vb.x - dx; vb.y = drag.vb.y - dy; apply();
    });
    svg.addEventListener('pointerup', e => { if (drag && drag.moved) { e.stopPropagation(); } drag = null; });
    svg.addEventListener('dblclick', () => { vb = { x: 0, y: 0, w: W, h: H }; apply(); });
    sc.zoom = (k) => { const cx = vb.x + vb.w / 2, cy = vb.y + vb.h / 2; vb = { w: vb.w * k, h: vb.h * k, x: cx - vb.w * k / 2, y: cy - vb.h * k / 2 }; apply(); };
    sc.fit = () => { vb = { x: 0, y: 0, w: W, h: H }; apply(); };
  }
  window.SCH = { renderScene, colors: C };
  window.EXPERIMENTS = window.EXPERIMENTS || [];
})();
```

---

### 附录 B-2：页面编排逻辑（原样粘贴，放在数据 script 之后）

```js
(function(){
  const navList = document.getElementById('navlist');
  const sections = document.getElementById('sections');
  const scenes = {};
  function h(html){ const d=document.createElement('div'); d.innerHTML=html.trim(); return d.firstChild; }
  function esc(s){ return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;'); }
  EXPERIMENTS.forEach((exp, idx) => {
    const a = h(`<a class="nav" href="#${exp.id}">${exp.nav}<small>${exp.navsub||''}</small></a>`);
    a.addEventListener('click', e => { e.preventDefault(); activate(exp.id); });
    navList.appendChild(a);
    const sec = h(`<section class="exp-section" id="${exp.id}"></section>`);
    const badges = (exp.meta||[]).map(m=>`<span class="badge ${m[1]||''}">${m[0]}</span>`).join('');
    sec.appendChild(h(`<div class="exp-head"><h2>${exp.title}</h2><div class="badges">${badges}</div>${exp.summary?`<div class="summary"><span class="lab">这个实验做什么</span>${exp.summary}</div>`:''}</div>`));
    const tb = h(`<div class="toolbar">
        <button data-act="fit">⛶ 适配</button>
        <button data-act="zin">＋ 放大</button>
        <button data-act="zout">－ 缩小</button>
        <input list="nets-${exp.id}" placeholder="🔍 高亮某网络（如 BUS0）" data-act="search">
        <button data-act="clear">✕ 取消高亮</button>
        <button data-act="print">🖨 打印本图</button>
      </div>`);
    sec.appendChild(tb);
    sec.appendChild(h(`<div class="net-status">悬停任意网络标号可高亮整条网络；点击可锁定（Esc 取消）</div>`));
    const wrap = h(`<div class="schwrap"></div>`);
    sec.appendChild(wrap);
    if (exp.legend) {
      sec.appendChild(h(`<div class="legendrow">网络配色：` + exp.legend.map(l =>
        `<span><span class="chipdot" style="background:${l[1]}"></span>${l[0]}</span>`).join('') + `</div>`));
    }
    (exp.notes||[]).forEach(n => sec.appendChild(h(`<div class="callout">${n}</div>`)));
    if (exp.bom) {
      const rows = exp.bom.map(r=>`<tr><td><b>${r[0]}</b></td><td class="mono">${r[1]}</td><td style="text-align:center">${r[2]}</td><td>${r[3]}</td></tr>`).join('');
      sec.appendChild(h(`<div class="card"><h3>元件清单（Proteus 库内检索名）</h3>
        <table class="tb"><tr><th>用途</th><th>Proteus 元件名</th><th>数量</th><th>关键设置 / 说明</th></tr>${rows}</table></div>`));
    }
    if (exp.steps) {
      sec.appendChild(h(`<div class="card"><h3>分块搭建顺序（与图中虚线框对应）</h3>
        <ol class="steps">${exp.steps.map(s=>`<li>${s}</li>`).join('')}</ol></div>`));
    }
    if (exp.roms) {
      const inner = exp.roms.map(r=>`<p style="margin:6px 0"><b>${r.chip}</b> ← <code>${r.file}</code>　${r.note||''}</p>`).join('');
      sec.appendChild(h(`<div class="card"><h3>存储器烧写</h3>${inner}
        <p style="margin:6px 0;color:#5a6048">操作：双击芯片 → Edit Component → <b>Image File</b> → 选中对应 .hex → OK。烧完在 Debug → Memory Contents 里核对说明书第 4 节表格。</p></div>`));
    }
    if (exp.tests) {
      const head = exp.tests.head.map(x=>`<th>${x}</th>`).join('');
      const rows = exp.tests.rows.map(r=>`<tr>${r.map(c=>`<td class="mono">${c}</td>`).join('')}</tr>`).join('');
      sec.appendChild(h(`<details><summary>✅ 通电测试与预期结果（节选自说明书第 5 节）</summary>
        <div class="card"><table class="tb"><tr>${head}</tr>${rows}</table>
        ${exp.testnote?`<p style="margin:8px 0 0;color:#5a6048">${exp.testnote}</p>`:''}</div></details>`));
    }
    if (exp.testGuide) sec.appendChild(buildTestGuide(exp.testGuide));
    if (exp.busDemo) sec.appendChild(buildBusDemo(exp.busDemo));
    sec.appendChild(h(`<details><summary>🔌 接线核对清单（按网络自动汇总，连完逐项打勾）</summary>
      <div class="card"><div class="netlist">渲染后生成…</div></div></details>`));
    if (exp.debug) {
      const rows = exp.debug.map(r=>`<tr><td>${r[0]}</td><td>${r[1]}</td></tr>`).join('');
      sec.appendChild(h(`<details><summary>🛠 调试速查（仿真不对时先查这里）</summary>
        <div class="card"><table class="tb"><tr><th>症状</th><th>大概率原因</th></tr>${rows}</table></div></details>`));
    }
    if (exp.footer) sec.appendChild(h(`<p style="color:#7d8470;font-size:12px;margin-top:14px">${exp.footer}</p>`));
    sections.appendChild(sec);
    tb.addEventListener('click', e => {
      const act = e.target.dataset && e.target.dataset.act, sch = scenes[exp.id];
      if (!act || !sch) return;
      if (act==='fit') sch.fit();
      if (act==='zin') sch.zoom(1/1.25);
      if (act==='zout') sch.zoom(1.25);
      if (act==='clear'){ sch.setHL(null); tb.querySelector('input').value=''; }
      if (act==='print') window.print();
    });
    tb.querySelector('input').addEventListener('change', e => {
      const sch = scenes[exp.id];
      if (sch && sch.netUse[e.target.value]) sch.setHL(e.target.value);
    });
  });
  function buildTestGuide(tg) {
    const det = h(`<details><summary>🧭 详细操作指南（逐步 · 每个开关何时为何状态 + 现象 + 原因）</summary>
      <div class="card"><div class="tguide"></div></div></details>`);
    const root = det.querySelector('.tguide');
    let html = '';
    if (tg.intro) html += `<p style="margin:0 0 10px;color:#5a6048">${tg.intro}</p>`;
    if (tg.controls && tg.controls.length) {
      html += `<table class="ctrls"><tr><th>信号 / 元件</th><th>作用</th><th>说明</th></tr>` +
        tg.controls.map(c => `<tr><td class="sig">${c.name}</td><td>${c.role||''}</td><td>${c.note||''}</td></tr>`).join('') +
        `</table>`;
    }
    (tg.rules||[]).forEach(r => html += `<div class="rule">⚠️ ${r}</div>`);
    if (tg.idle) html += `<div class="idle"><b>上电初始（安全态）：</b>${tg.idle}</div>`;
    const swChip = pair => {
      const name = pair[0], val = String(pair[1]);
      let cls = 'dat';
      if (val === '0') cls = 'lo'; else if (val === '1') cls = 'hi';
      else if (/按|press|脉冲|pulse|↑/.test(val)) cls = 'pulse';
      return `<span class="swc ${cls}">${name}${pair.length>1?'='+val:''}</span>`;
    };
    (tg.steps||[]).forEach(s => {
      html += `<div class="stp"><div class="hd"><span class="num">${s.n||''}</span>${s.title||''}</div><div class="bd">`;
      if (s.sw && s.sw.length) html += `<div class="swrow"><span class="lab">开关:</span>${s.sw.map(swChip).join('')}</div>`;
      if (s.act) html += `<div class="ln"><span class="k">动作</span><span class="v">${s.act}</span></div>`;
      if (s.show) html += `<div class="ln show"><span class="k">现象</span>${s.seg?`<span class="seg">${s.seg}</span>`:''}<span class="v">${s.show}</span></div>`;
      if (s.why) html += `<div class="ln"><span class="k">原因</span><span class="v" style="color:#5a6048;font-weight:400">${s.why}</span></div>`;
      html += `</div></div>`;
    });
    if (tg.outro) html += `<p style="margin:10px 0 0;color:#5a6048">${tg.outro}</p>`;
    root.innerHTML = html;
    return det;
  }
  function buildBusDemo(cfg) {
    const drivers = cfg.drivers.map(d => ({ ...d }));
    const det = h(`<details open><summary>🔴 总线冲突 · 可视化演示（无需 Proteus，点开关直接看红）</summary>
      <div class="card"><div class="busdemo"></div></div></details>`);
    const root = det.querySelector('.busdemo');
    const presets = (cfg.presets || []).map((p, i) => `<button data-p="${i}">${p.label}</button>`).join('');
    root.innerHTML =
      (cfg.note ? `<p style="margin:0 0 10px;color:#5a6048">${cfg.note}</p>` : '') +
      (presets ? `<div class="presets"><span style="color:#8a8f7c;font-size:12px;align-self:center">一键预设：</span>${presets}</div>` : '') +
      `<div class="drvlist"></div><div class="busout"></div>`;
    const list = root.querySelector('.drvlist');
    const out = root.querySelector('.busout');
    const hex2 = v => v.toString(16).toUpperCase().padStart(2, '0');
    const bitCells = (val, big) => {
      let s = `<div class="bits${big ? ' busbits' : ''}">`;
      for (let b = 7; b >= 0; b--) { const on = (val >> b) & 1; s += `<div class="bit ${on ? 'one' : 'zero'}">${on}</div>`; }
      return s + `</div>`;
    };
    drivers.forEach((d, i) => {
      list.appendChild(h(
        `<div class="drv" data-i="${i}">
           <span class="nm">${d.label}</span>
           <span class="src">源:${d.src}</span>
           <span class="en${d.enabled ? ' on' : ''}" data-en>${d.en} = ${d.enabled ? '0 · 使能↑' : '1 · 断开'}</span>
           <span class="valbox"><label>值</label><input class="hex" maxlength="2" value="${hex2(d.val)}"> <span class="bitprev">${bitCells(d.val)}</span></span>
         </div>`));
    });
    function compute() {
      const bits = []; let conflict = false, allZ = true;
      for (let b = 0; b < 8; b++) {
        let driven = null, bad = false;
        drivers.forEach(d => { if (!d.enabled) return; const bit = (d.val >> b) & 1; if (driven === null) driven = bit; else if (driven !== bit) bad = true; });
        if (driven === null) bits[b] = 'Z';
        else if (bad) { bits[b] = 'X'; conflict = true; allZ = false; }
        else { bits[b] = driven; allZ = false; }
      }
      return { bits, state: conflict ? 'conflict' : (allZ ? 'hiz' : 'ok') };
    }
    function render() {
      drivers.forEach((d, i) => {
        const row = list.querySelector(`.drv[data-i="${i}"]`);
        const en = row.querySelector('[data-en]');
        en.classList.toggle('on', d.enabled);
        en.textContent = `${d.en} = ${d.enabled ? '0 · 使能↑' : '1 · 断开'}`;
        row.querySelector('.bitprev').innerHTML = bitCells(d.val);
      });
      const r = compute();
      let cells = '<div class="bits busbits">';
      for (let b = 7; b >= 0; b--) {
        const v = r.bits[b];
        if (v === 'X') cells += `<div class="bit x" title="位${b}：两路驱动 0 与 1 相撞">X</div>`;
        else if (v === 'Z') cells += `<div class="bit z" title="位${b}：无驱动（高阻）">Z</div>`;
        else cells += `<div class="bit ${v ? 'one' : 'zero'}">${v}</div>`;
      }
      cells += '</div>';
      const axis = '<div class="axis">' + [7,6,5,4,3,2,1,0].map(b => `<span>${b}</span>`).join('') + '</div>';
      let col, bg, verdict, right;
      if (r.state === 'conflict') {
        col = '#8a160a'; bg = '#fdecea';
        const n = r.bits.filter(x => x === 'X').length;
        verdict = `🔴 总线冲突 CONTENTION`;
        right = `<span style="color:#a3271a">${n} 位相撞 → 显示乱码 / 探针闪红。这就是 Proteus 把总线标红的情形！</span>`;
      } else if (r.state === 'hiz') {
        col = '#aaa'; bg = '#f4f3ea';
        verdict = `⚪ 总线高阻 Hi-Z`;
        right = `<span style="color:#8a8f7c">三态全断，无人驱动，显示器灰/乱跳（正常）。</span>`;
      } else {
        let v = 0; r.bits.forEach((x, i) => { if (x === 1) v |= (1 << i); });
        col = '#1e6b22'; bg = '#eef6ea';
        verdict = `✅ 总线正常`;
        right = `<span class="hexbig" style="color:#a3271a">${hex2(v)}</span><span style="color:#5a6048">H · 单一来源驱动，显示稳定</span>`;
      }
      out.innerHTML = `<div class="busrow" style="border-color:${col};background:${bg}">
          <span class="verdict" style="color:${col}">${verdict}</span>
          <div><div style="font-size:10px;color:#a8ad97;margin-bottom:2px">BUS7 ← 位 → BUS0</div>${cells}${axis}</div>
          <div style="display:flex;align-items:baseline;gap:8px;flex-wrap:wrap">${right}</div>
        </div>`;
    }
    root.addEventListener('click', e => {
      const en = e.target.closest('[data-en]');
      if (en) { const i = +en.closest('.drv').dataset.i; drivers[i].enabled = !drivers[i].enabled; render(); return; }
      const pb = e.target.closest('[data-p]');
      if (pb) {
        const p = cfg.presets[+pb.dataset.p];
        drivers.forEach(d => { const s = p.set[d.key]; if (s) { d.enabled = s[0]; d.val = s[1]; } });
        list.querySelectorAll('.drv').forEach((row, i) => { row.querySelector('input.hex').value = hex2(drivers[i].val); });
        render();
      }
    });
    root.addEventListener('input', e => {
      const inp = e.target.closest('input.hex');
      if (!inp) return;
      const i = +inp.closest('.drv').dataset.i;
      const v = parseInt(inp.value.replace(/[^0-9a-fA-F]/g, ''), 16);
      drivers[i].val = isNaN(v) ? 0 : (v & 0xFF);
      render();
    });
    render();
    return det;
  }
  function buildNetlist(exp, sc, sec) {
    const order = n => n==='VCC'?2:(n==='GND'?1:0);
    const nets = Object.keys(sc.netUse).sort((a,b)=> order(a)-order(b) ||
      a.localeCompare(b, 'en', {numeric:true}));
    const dl = document.createElement('datalist'); dl.id = `nets-${exp.id}`;
    nets.forEach(n => { const o=document.createElement('option'); o.value=n; dl.appendChild(o); });
    sec.appendChild(dl);
    const rows = nets.map(n => {
      const pts = sc.netUse[n];
      const col = sc.color(n);
      return `<tr><td style="white-space:nowrap"><input type="checkbox"> <span class="netchip" data-n="${esc(n)}" style="color:${col};border-color:${col}">${esc(n)}</span></td>
        <td style="text-align:center">${pts.length}</td><td class="mono" style="font-size:11.5px">${pts.map(esc).join('　')}</td></tr>`;
    }).join('');
    const div = sec.querySelector('.netlist');
    div.innerHTML = `<table class="tb"><tr><th>✔ 网络</th><th>点数</th><th>该网络上的全部连接点（同名标号即相连）</th></tr>${rows}</table>`;
    div.addEventListener('click', e => {
      const c = e.target.closest('.netchip');
      if (c) { sc.setHL(c.dataset.n); sec.querySelector('.schwrap').scrollIntoView({behavior:'smooth',block:'center'}); }
    });
  }
  function activate(id) {
    document.querySelectorAll('.exp-section').forEach(s=>s.classList.toggle('active', s.id===id));
    document.querySelectorAll('#side a.nav').forEach(a=>a.classList.toggle('active', a.hash===`#${id}`));
    const exp = EXPERIMENTS.find(e=>e.id===id);
    if (exp && !scenes[id]) {
      const sec = document.getElementById(id);
      scenes[id] = SCH.renderScene(sec.querySelector('.schwrap'), exp);
      buildNetlist(exp, scenes[id], sec);
    }
    localStorage.setItem('proteus-sch-tab', id);
    history.replaceState(null,'',`#${id}`);
  }
  document.addEventListener('keydown', e => {
    if (e.target.tagName==='INPUT') return;
    const cur = EXPERIMENTS.findIndex(x=>document.getElementById(x.id).classList.contains('active'));
    if (e.key==='ArrowRight' && cur < EXPERIMENTS.length-1) activate(EXPERIMENTS[cur+1].id);
    if (e.key==='ArrowLeft' && cur > 0) activate(EXPERIMENTS[cur-1].id);
  });
  if (location.search.includes('shot')) document.body.classList.add('shot');
  const want = location.hash.slice(1) || localStorage.getItem('proteus-sch-tab');
  activate(EXPERIMENTS.some(e=>e.id===want) ? want : EXPERIMENTS[0].id);
})();
```

---

## 七、最小完整示例（DS 可仿照此结构写数据段）

下面是一个"两位数据开关 → 74LS244 三态缓冲 → 8 位总线 → 数码管显示"的**数据段**示例（只展示 `★你写的数据★` 部分，其余照抄附录）：

```js
(function(){
  const items = [
    { t:'block', x:40,  y:80,  w:300, h:360, title:'① 数据源：8位开关 →244→ 总线' },
    { t:'block', x:760, y:80,  w:360, h:240, title:'② 显示：总线十六进制' },
    { t:'block', x:760, y:360, w:300, h:200, title:'控制开关' },

    // 中间竖一条 8 位总线
    { t:'bus', pts:[[560,90],[560,560]], label:'BUS[0..7]', tipnet:'BUS0..BUS7' },

    // ① 8 位数据开关 → 244
    { t:'swbank', ref:'SW_D', x:70, y:120, title:'8位数据开关',
      nets:['DIN0','DIN1','DIN2','DIN3','DIN4','DIN5','DIN6','DIN7'] },
    { t:'chip', ref:'U1', part:'74LS244', x:280, y:120, note:'开关→总线 三态缓冲',
      l:[[2,'1A1','DIN0'],[4,'1A2','DIN1'],[6,'1A3','DIN2'],[8,'1A4','DIN3'],
         [11,'2A1','DIN4'],[13,'2A2','DIN5'],[15,'2A3','DIN6'],[17,'2A4','DIN7'],
         null,[1,'~1G','/SW_BUS'],[19,'~2G','/SW_BUS']],
      r:[[18,'1Y1','BUS0'],[16,'1Y2','BUS1'],[14,'1Y3','BUS2'],[12,'1Y4','BUS3'],
         [9,'2Y1','BUS4'],[7,'2Y2','BUS5'],[5,'2Y3','BUS6'],[3,'2Y4','BUS7']] },

    // ② 显示：高/低 4 位数码管
    { t:'seg7', ref:'SEG_H', x:820, y:150, color:'red', nets:['BUS4','BUS5','BUS6','BUS7'], label:'高4位' },
    { t:'seg7', ref:'SEG_L', x:980, y:150, color:'red', nets:['BUS0','BUS1','BUS2','BUS3'], label:'低4位' },

    // 控制：/SW_BUS 三态使能（低有效）
    { t:'swsig', ref:'SW1', x:800, y:400, net:'/SW_BUS' },
    { t:'text',  x:790, y:520, s:'/SW_BUS=0 → 开关值上总线；=1 → 断开(高阻)', size:10, color:'#8a6d3b', sans:true },
  ];

  EXPERIMENTS.push({
    id:'demo1',
    nav:'演示 · 开关上总线',
    navsub:'244 三态 → 数码管',
    title:'演示 —— 8位开关经74LS244上总线并显示',
    summary:'最小总线演示：8 位拨码开关经 <b>74LS244</b> 三态缓冲送上单总线，由两片 7SEG-BCD 以十六进制显示。',
    canvas:[1180, 600],
    netColors:[['BUS','#0b41c0'],['DIN','#00788a'],['/','#c02845']],
    legend:[['总线 BUS0..7','#0b41c0'],['开关数据 DIN0..7','#00788a'],['三态使能(低有效)','#c02845']],
    notes:['74LS244 是三态缓冲：~1G/~2G=0 时数据通过，=1 时输出高阻，与总线分时复用的基础。'],
    bom:[
      ['8位数据开关','DIPSW_8（或 8×SW-SPDT）','1','数据源 DIN0..7'],
      ['三态缓冲器','74LS244','1','开关→总线，使能 /SW_BUS（低有效）'],
      ['BCD数码管','7SEG-BCD','2','高/低 4 位十六进制显示'],
      ['控制开关','SW-SPDT','1','/SW_BUS'],
    ],
    steps:[
      '<b>①</b> 画 8 位总线，分支统一贴 BUS0..BUS7。',
      '<b>②</b> 开关组接 244 输入端 1A/2A，输出 1Y/2Y 接 BUS。',
      '<b>③</b> ~1G、~2G 并联接 /SW_BUS 开关。',
      '<b>④</b> BUS7..4 → 高位数码管，BUS3..0 → 低位。',
    ],
    tests:{
      head:['步','操作','预期'],
      rows:[
        ['1','/SW_BUS=1','总线高阻，显示灰/乱（正常）'],
        ['2','开关置 3CH，/SW_BUS=0','显示 3C'],
        ['3','改开关为 A5H','显示 A5'],
      ],
    },
    debug:[
      ['显示乱跳','/SW_BUS=1 总线无驱动属正常'],
      ['显示不变','开关网络名与 244 输入端拼写不一致'],
    ],
    items,
  });
})();
```

---

### 给 DeepSeek 的一句话总结
> **引擎和样式照抄附录，你只写两样东西：① `items[]` 里的元件声明（跨件连接全用同名"网络标号"），② `EXPERIMENTS.push({...})` 的元数据。** 严格对齐网络名、坐标不重叠、时钟脚用按钮/DClock、74 芯片只列需手接的使能脚——即可生成与原系列一致的演示 HTML。
