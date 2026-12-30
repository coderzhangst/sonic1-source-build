# 日版 Sonic the Hedgehog 1 源码构建教程

目标：从源码树构建可运行的 512KB SEGA Mega Drive ROM。五件产物（AC / TBL / ACTTBL / DATA / HEGBNK）全部来自源码，构建结果与 1991 年世嘉原版 ROM 逐字节一致。

环境：Ubuntu系的Linux。

## 0. 构建原理

普通程序的构建是 编译 → 汇编 → 链接：编译器把高级语言变成汇编代码，汇编器把汇编变成机器码目标文件，链接器把多个目标文件拼成可执行文件。

游戏是**纯汇编**写的，没有"编译"这一步，只有后两步：

1. **汇编（使用 x68k 工具，zip包里自带）**：把 `.ASM` / `.S` 源文件翻译成 `.OBJ` 目标文件——每条指令变成机器码，模块内部地址已定，模块之间的引用还是未解析的符号；
2. **链接（使用 l68 工具，zip包里自带）**：按 `.LNK` 控制文件里的对象列表和顺序，把多个 `.OBJ` 拼成一份带绝对地址的 `.S28`（Motorola S-Record 格式，烧录器/模拟器直接加载）。

整个 ROM 由五份**独立汇编+链接**的组件（各带固定地址的代码/数据块）平铺拼成：AC（主程序）、DATA（图块/关卡数据）、TBL（运行时搬入 RAM 的代码）、ACTTBL（动作脚本表）、HEGBNK（Z80 声驱），每份按自己的地址区间直接铺进 512KB 空间，剩下没有填到的地方补 0xFF——不叠加、不压缩，像铺瓷砖一样。

## 1. 安装依赖

```bash
sudo apt update
sudo apt install -y dosbox-x srecord mednafen libarchive-zip-perl
```

## 2. 建目录、放压缩包、解压

```bash
mkdir ~/sonic_proj
```

下载 `Sonic Source Code.zip`（由于版权原因，这里不提供下载链接），先把它挪进 `~/sonic_proj` 再解压：

```bash
mv "/下载路径/Sonic Source Code.zip" ~/sonic_proj/
cd ~/sonic_proj
unzip "Sonic Source Code.zip"
```

把 1991 年原版产物挪走留作对比（构建会重新生成这些文件，源树里不留现成产物）：

```bash
mkdir ref1991
mv SONIC1/JPN/AC.S28 \
   SONIC1/JPN/TBL.S28 \
   SONIC1/JPN/ACTTBL.S28 \
   SONIC1/JPN/DATA/DATA.S28 \
   SONIC1/SND/HEGBNK.S28 \
   SONIC1/SND/HEGVDT.S28 \
   ref1991/
ls ref1991/
```

## 3. 准备控制文件与批处理（Linux 终端下执行）

DOSBox 启动后看不到挂载目录里新建的文件，所以所有文件必须在启动前创建好。以下 Linux 命令均以 ~/sonic_proj 为当前目录（第 2 步已 cd 进去）。

l68 需要 .LNK 控制文件，否则进入交互模式报 Not Enough Memory。需要按 DOS 要求的文本文件格式创建：三个文件都是 CRLF 换行、结尾 0x1A：

```bash
printf 'tbl\r\n0\r\n\r\ntbl\r\n_\r\ns\r\n\x1a' > SONIC1/JPN/TBL.LNK
printf 'acttbl\r\n0\r\n\r\nacttbl\r\n_\r\ns\r\n\x1a' > SONIC1/JPN/ACTTBL.LNK
printf 'HEGVDT\r\n0\r\n\r\nHEGVDT\r\n_\r\ns\r\n\x1a' > SONIC1/SND/HEGVDT.LNK
```

编译批处理（链接统一单独放，每个脚本以 l68 收尾）：

```bash
printf '%s\r\n' 'C:' 'call al all' > SONIC1/JPN/MAIN.BAT
printf '%s\r\n' 'C:' 'x68k -q tbl' 'x68k -q acttbl' > SONIC1/JPN/TBLACT.BAT
printf '%s\r\n' 'C:' 'l68 tbl' > SONIC1/JPN/TBLINK.BAT
printf '%s\r\n' 'C:' 'cd data' 'l68 data' > SONIC1/JPN/DATALINK.BAT
printf '%s\r\n' 'C:' 'l68 acttbl' > SONIC1/JPN/ACTLINK.BAT
printf '%s\r\n' 's:' 'l68 HEGVDT' > SONIC1/SND/VDLINK.BAT
```

BNK.BAT 单独建（30 个声驱源文件，每个一行）：

```bash
printf '%s\r\n' \
  's:' \
  'x68k -q HEGCNT' \
  'x68k -q HEGPSG' \
  'x68k -q HEGCMD' \
  'x68k -q HEGSETB' \
  'x68k -q HEGTB' \
  'x68k -q HEGPCM' \
  'x68k -q HEGSNG81.S' \
  'x68k -q HEGSNG82.S' \
  'x68k -q HEGSNG83.S' \
  'x68k -q HEGSNG84.S' \
  'x68k -q HEGSNG85.S' \
  'x68k -q HEGSNG86.S' \
  'x68k -q HEGSNG87.S' \
  'x68k -q HEGSNG88.S' \
  'x68k -q HEGSNG89.S' \
  'x68k -q HEGSNG8A.S' \
  'x68k -q HEGSNG8B.S' \
  'x68k -q HEGSNG8C.S' \
  'x68k -q HEGSNG8D.S' \
  'x68k -q HEGSNG8E.S' \
  'x68k -q HEGSNG8F.S' \
  'x68k -q HEGSNG90.S' \
  'x68k -q HEGSNG91.S' \
  'x68k -q HEGSNG92.S' \
  'x68k -q HEGSNG93.S' \
  'x68k -q HEGSE1.S' \
  'x68k -q HEGSE2.S' \
  'x68k -q HEGSE3.S' \
  'x68k -q HEGBSE.S' \
  'x68k -q HEGVDT' \
  'l68 all' \
  > SONIC1/SND/BNK.BAT
```

确认批处理都建出来了：

```bash
ls -l SONIC1/JPN/MAIN.BAT SONIC1/JPN/TBLACT.BAT SONIC1/JPN/TBLINK.BAT \
        SONIC1/JPN/DATALINK.BAT SONIC1/JPN/ACTLINK.BAT SONIC1/SND/BNK.BAT SONIC1/SND/VDLINK.BAT
```

说明：MAIN.BAT = 主程序全部汇编+链接（4.1，借用源树自带的 AL.BAT），TBLACT.BAT = TBL/ACTTBL 汇编（4.2），TBLINK.BAT = TBL 链接（4.3），DATALINK.BAT = DATA 链接（4.4），ACTLINK.BAT = ACTTBL 链接（4.5），BNK.BAT = 声驱汇编文件+链接（4.6），VDLINK.BAT = HEGVDT 链接（4.7）。歌曲/音效源是 `.S` 后缀，其余是 `.asm`。

注意：

1. `al` 本身是批处理文件（AL.BAT），批处理里调用另一个批处理必须加**call**，否则转交控制权后执行完是不会返回的；
2. `l68` 运行时会从调用它的批处理文件里多读一行——紧跟其后那条命令会「被吃掉」不执行。所以每个批处理里 `l68` 必须是最后一行，后面不放任何命令；我在 DOS 提示符下手动执行则没有这个问题。

## 4. 启动 DOS 并编译

编译顺序：先在 C: 盘完成全部编译与链接（4.1–4.5），再切到 s: 盘编译声驱（4.6–4.7）。

```bash
mkdir -p SONIC1/JPN/OBJ && \
SDL_VIDEODRIVER=x11 SDL_RENDER_DRIVER=software LIBGL_DRI3_DISABLE=true PAN_MESA_DEBUG=noafbc \
  dosbox-x \
  -set "output=surface" \
  -set "cpu cycles=53000" \
  -c "mount c $PWD/SONIC1/JPN" \
  -c "mount h $PWD/SONIC1/JPN/OBJ" \
  -c "mount s $PWD/SONIC1/SND" \
  -c "mount v $PWD/SONIC3in1/MC68K" \
  -c 'PATH %PATH%;V:\\;s:\\' \
  -c "c:"
```

说明：C: = SONIC1/JPN 源码，H: = OBJ 中间产物盘，s: = 声驱源码，V: = SONIC3in1/MC68K 工具链（x68k/l68），已加入 PATH。dosbox-x 的 mount 参数要求绝对路径，这里用 $PWD 拼接（所以执行前必须先 cd 到 ~/sonic_proj）；本文其余 Linux 命令也都以 ~/sonic_proj 为当前目录。窗口关了的话重新执行上面这条命令即可。

### 4.1 主程序（C: 盘下执行）

在 dosbox-x 窗口内的 DOS 提示符下执行：

```batch
main
```

成功标志：x68k 逐文件汇编全部无 error（编译时间比较长），最后链接生成 OBJ/AC.S28。`cf` / `erx68k` 报 Bad command 不影响，因为缺失 ICE 调试工具，可忽略。

### 4.2 TBL / ACTTBL 汇编（C: 盘下执行）

在 dosbox-x 窗口内的 DOS 提示符下执行：

```batch
tblact
```

成功标志：`x68k -q` 无报错输出即成功，生成 TBL.OBJ 和 ACTTBL.OBJ。本步只汇编不链接，没有 S28 输出是正常的。

### 4.3 TBL 链接（C: 盘下执行）

在 dosbox-x 窗口内的 DOS 提示符下执行：

```batch
tblink
```

成功标志：`l68 tbl` 报 Link Errors: 0，生成 TBL.S28。

### 4.4 DATA 链接（C: 盘下执行）

在 dosbox-x 窗口内的 DOS 提示符下执行：

```batch
datalink
```

成功标志：`l68 data` 报 Link Errors: 0，生成 DATA.S28。

### 4.5 ACTTBL 链接（C: 盘下执行）

4.4 执行完当前目录在 C:\DATA，先退回根目录再执行：

```batch
cd ..
actlink
```

成功标志：`l68 acttbl` 报 Link Errors: 0，生成 ACTTBL.S28。

### 4.6 声驱 HEGBNK（S: 盘下执行）

声驱的源都在 s: 盘，切过去编译：

```batch
s:
bnk
```

`x68k -q` 无输出即成功，成功标志：`l68 all` 报 Link Errors: 0，生成 HEGBNK.S28。

### 4.7 HEGVDT 链接（S: 盘下执行）

4.6 执行完已经在 s: 盘，直接执行：

```batch
vdlink
```

成功标志：`l68 HEGVDT` 报 Link Errors: 0，生成 HEGVDT.S28。

编译和链接完成，关闭 dosbox-x。

```batch
exit
```

### 4.8 产物时间戳确认（Linux 终端下执行）

```bash
ls -l SONIC1/JPN/OBJ/AC.S28 SONIC1/JPN/DATA/DATA.S28
ls -l SONIC1/JPN/TBL.S28 SONIC1/JPN/ACTTBL.S28
ls -l SONIC1/SND/HEGBNK.S28 SONIC1/SND/HEGVDT.S28
```

时间戳都应为当天。如果某个文件显示 1991 年的日期，说明它是源树自带原版、本次没有重新生成——回到对应步骤重跑；不要在源树里留着它继续往下走。

## 5. 合并产物、填充空隙并自检

先把声驱两份 S28 合并成 JPN 布局的 SOUND/HEGBNK.S28：

```bash
srec_cat SONIC1/SND/HEGBNK.S28 \
         SONIC1/SND/HEGVDT.S28 \
         -o SONIC1/JPN/SOUND/HEGBNK.S28 -mot -address-length=3
```

512KB ROM 布局（竖向，地址从上到下递增）：

```javascript
0x000000 ◀┐
          │ AC 主程序（内含 ROM 头）    123,506 B   ← main
0x01E271 ◀┘
          ↕ 空隙（填 0xFF）               1,166 B
0x01E700 ◀┐
          │ DATA 图块/关卡数据          278,976 B   ← datalink
0x0628BF ◀┘
          ↕ 空隙（填 0xFF）                  64 B
0x062900 ◀┐
          │ TBL（运行时搬入 RAM）        34,340 B   ← tblink
0x06AF23 ◀┘
          ↕ 空隙（填 0xFF）                 220 B
0x06B000 ◀┐
          │ ACTTBL 动作脚本表            25,428 B   ← actlink
0x071353 ◀┘
          ↕ 空隙（填 0xFF）               1,596 B
0x071990 ◀┐
          │ HEGBNK 声驱主体              31,992 B   ← bnk（l68 all）
0x079687 ◀┘
0x079688 ◀┐
          │ HEGVDT 声驱语音表            27,000 B   ← bnk（l68 HEGVDT）
0x07FFFF ◀┘
```

按 ROM 布局合并五个 S28：

```bash
srec_cat SONIC1/JPN/OBJ/AC.S28 \
         SONIC1/JPN/TBL.S28 \
         SONIC1/JPN/ACTTBL.S28 \
         SONIC1/JPN/DATA/DATA.S28 \
         SONIC1/JPN/SOUND/HEGBNK.S28 \
         -o /tmp/sonic_native.bin -binary
```

填充空隙：五份组件之间的空隙在真实卡带里是 EPROM 的空白状态（0xFF），而 srec_cat 拼接时默认填 0x00。不填成 0xFF，算出来的哈希值会与世嘉原版 ROM 的哈希值对不上。

自检校验：游戏 0x300 处对全 ROM（0x200~结尾）求 16 位和，与 ROM 头部（偏移地址 0x100-0x1FF 的 256 字节元数据区：机型名、序列号、校验字、区域码等，由 MAIN.ASM 里的 dc.b 定义）偏移 0x18E 处的校验字比较，如果不相等，模拟器运行时会红屏。求和范围覆盖整个 ROM，四段空隙也在其中，若空隙全填 0x00 而非 0xFF，自检就会失败。

```bash
python3 - <<'PY'
b = bytearray(open('/tmp/sonic_native.bin','rb').read())
if len(b) < 0x80000:
    b += b'\xff' * (0x80000 - len(b))
for s,e in [(0x01E272,0x01E6FF),(0x0628C0,0x0628FF),(0x06AF24,0x06AFFF),(0x071354,0x07198F)]:
    b[s:e+1] = b'\xff' * (e-s+1)
end = int.from_bytes(b[0x1A4:0x1A8],'big')
if end % 2: end -= 1
s = 0
for a in range(0x200, end+2, 2):
    s = (s + ((b[a]<<8)|b[a+1])) & 0xFFFF
hdr = int.from_bytes(b[0x18E:0x190],'big')
assert s == hdr, "自检不通过: 计算=0x%04X ROM 头=0x%04X" % (s, hdr)
open('sonic1.md','wb').write(b)
print("自检通过 (0x%04X) -> sonic1.md" % s)
PY
```

校验不过说明前面某件产物不对，回去查，不要改 ROM 里存的求和结果。

确认产物时间戳（应为当天）：

```bash
ls -l sonic1.md
```

与 1991 年原版逐字节对比（无输出 = 一致）：

```bash
cmp SONIC1/JPN/OBJ/AC.S28 ref1991/AC.S28
cmp SONIC1/JPN/TBL.S28 ref1991/TBL.S28
cmp SONIC1/JPN/ACTTBL.S28 ref1991/ACTTBL.S28
cmp SONIC1/JPN/DATA/DATA.S28 ref1991/DATA.S28
cmp SONIC1/SND/HEGBNK.S28 ref1991/HEGBNK.S28
cmp SONIC1/SND/HEGVDT.S28 ref1991/HEGVDT.S28
```

终极校验：与 No-Intro 数据库（https://datomatic.no-intro.org/index.php?page=show_record&s=32&n=1230）存储的「Sonic The Hedgehog (Japan, Europe, Korea) (En) (Rev A)」公布的正版卡带 dump 的校验值：

- 大小：524288 字节（512KB）
- CRC32：`afe05eee`
- MD5：`09dadb5071eb35050067a32462e39c5f`
- SHA-1：`69e102855d4389c3fd1a8f3dc7d193f8eee5fe5b`
- SHA-256：`1b7f6635bd713f37f3c2f44f302b872c2e3c5f56e63637918dad4637146900fd`

```bash
cd ~/sonic_proj

sha256sum -c <<< "1b7f6635bd713f37f3c2f44f302b872c2e3c5f56e63637918dad4637146900fd  sonic1.md"
sha1sum -c <<< "69e102855d4389c3fd1a8f3dc7d193f8eee5fe5b  sonic1.md"
md5sum  -c <<< "09dadb5071eb35050067a32462e39c5f  sonic1.md"
[ "$(crc32 sonic1.md)" = "afe05eee" ] && echo "crc32 成功" || echo "crc32 失败"
```

三条全 OK 即证明与正版卡带逐字节一致；出现"失败"则回查构建。

## 6. 测试 ROM

```bash
SDL_VIDEODRIVER=x11 SDL_RENDER_DRIVER=software LIBGL_ALWAYS_SOFTWARE=1 LIBGL_DRI3_DISABLE=1 PAN_MESA_DEBUG=noafbc \
  mednafen -force_module md -md.region domestic_ntsc sonic1.md
```

| 选项                         | 含义                                                         |
| ---------------------------- | ------------------------------------------------------------ |
| `SDL_VIDEODRIVER=x11`        | 强制 SDL2 走 X11 显示后端，避免某些Linux发行版下 Wayland/KMSDRM 导致黑屏 |
| `SDL_RENDER_DRIVER=software` | SDL2 的 2D 绘制用纯软件渲染，某些Linux发行版用 OpenGL 会报错 |
| `LIBGL_ALWAYS_SOFTWARE=1`    | Mesa 的 OpenGL 强制走软件光栅化（llvmpipe），绕开虚拟 GPU    |
| `LIBGL_DRI3_DISABLE=1`       | 禁用 Mesa 的 DRI3 缓冲交换，避免 VNC 下花屏                  |
| `PAN_MESA_DEBUG=noafbc`      | 关闭 Mali GPU Panfrost 驱动的 AFBC 帧缓冲压缩，防止画面损坏  |

预期：SEGA 标志 → 标题画面（有音乐）→ 正常进游戏。Esc 退出。

**键位**（官方默认）：方向 = `W/A/S/D`；A = 小键盘 `3`；B = 小键盘 `2`；C = 小键盘 `1`；Start = 回车。
快进 = `` ` ``（反引号）；F5/F7 = 存/读档；F1 = 帮助屏（列全部键位）；F11 = 硬复位；Esc = 退出。
改绑：游戏中按 `ALT+SHIFT+1` 逐键重绑。官方文档：https://mednafen.github.io/documentation/

**Windows 下测试**：可下载 blastem 模拟器（https://www.retrodev.com/blastem/blastem-win64-1.0.0.zip），解压后打开模拟器载入 `sonic1.md` 运行即可。

## 免责声明

本教程仅用于学习与技术研究，演示 1991 年 SEGA Mega Drive 游戏《刺猬索尼克》的构建流程。

- 游戏源代码及相关资产的著作权归 SEGA 及其权利方所有。本仓库**不包含**任何游戏源码、ROM 或二进制文件，也不提供获取途径；使用者须自行取得源码，并自行承担相应的法律责任。
- 作者与 SEGA 无任何关联，未获得其授权、认可或赞助。
- 以本教程构建出的 ROM 等产物仍属世嘉权利范围，不在本仓库开源协议的授权之内。
- 因使用本教程内容而产生的任何直接或间接后果，由使用者自行承担。

如权利方认为本教程内容存在侵权，请联系作者，将立即删除相关内容。
