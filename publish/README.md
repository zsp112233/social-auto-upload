# 猫咪 vlog 发布

两集竖屏成片，发到抖音、视频号、B 站，小红书改用手发。步骤只在 Mac 上由你本人执行。

本目录是文案和操作说明。不要改 `uploader/` 或 `sau_commands/`，不要启动 `sau_backend.py` 或前端，不要把账号、密码、验证码、Cookie 写进仓库。

文案在 [`config.yaml`](config.yaml)。每个平台各有自己的正文和标签，是文案包原文。标题、分区、文件名和发布顺序不改。

| 集 | 成片文件名 | 画面 | 规格 | 哪天发 |
| --- | --- | --- | --- | --- |
| ep1 | `publish/ep1-onsen-30s.mp4` | 雪天泡温泉 | 30 秒，720x1280 | 第一天 |
| ep2 | `publish/ep2-ramen-30s.mp4` | 深夜拉面馆 | 30 秒，720x1280 | 第二天 |

现在目录里只有 `*.placeholder.txt`。那是待替换说明，不是视频。把真实 mp4 放到上表的文件名上，再开始发布。`publish/*.mp4` 已被 git 忽略，留在本机，不要提交，也不要同步到网盘。

下面命令里的 `cat-vlog` 只是本机 Cookie 文件的别名，对应 `cookies/douyin_cat-vlog.json` 这一类文件。它不是平台用户名，也不是密码。

## Mac 安装

系统需要能装 Python 3.10–3.12。`uv sync` 会按项目要求准备解释器。

1. 安装 uv，然后新开一个终端，让 `uv` 进入 PATH：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. 克隆这个 fork（`zsp112233/social-auto-upload`），不要克隆上游 `dreammis/social-auto-upload`。合并进 `main` 之后用 `main`；合并前检出带 `publish/` 的分支。

```bash
git clone https://github.com/zsp112233/social-auto-upload.git
cd social-auto-upload
uv sync
cp conf.example.py conf.py
```

`conf.py` 已被 git 忽略。保持示例里的空 Chrome 路径即可，浏览器用下一步安装的 Patchright Chromium。不要把账号写进 `conf.py`。

3. 安装 Patchright Chromium：

```bash
PLAYWRIGHT_DOWNLOAD_HOST="https://npmmirror.com/mirrors/playwright" uv run patchright install chromium
uv run sau --help
```

`uv run sau --help` 能打出平台列表，就说明命令入口可用。不要运行 `python sau_backend.py`，也不要启动 `sau_frontend`。

## 登录

每条登录只做一次。扫码必须你本人来。Cookie 写在仓库根目录的 `cookies/`，这个目录已被 git 忽略。

不要把 `cookies/`、登录二维码图片、`qrcode.png` 提交到 git，也不要同步到 iCloud、百度网盘或其他网盘。换电脑就在那台机器上重新扫码。

抖音和视频号请加 `--headed`，这样会打开可见的浏览器窗口。B 站登录走 `biliup`，在当前终端显示二维码；终端显示不全时，打开当前目录的 `qrcode.png` 再扫。扫完可以删掉这些二维码图片。

```bash
uv run sau douyin login --account cat-vlog --headed
uv run sau tencent login --account cat-vlog --headed
uv run sau bilibili login --account cat-vlog
```

扫码完成后核对登录态。输出 `valid` 再发视频。

```bash
uv run sau douyin check --account cat-vlog
uv run sau tencent check --account cat-vlog
uv run sau bilibili check --account cat-vlog
```

小红书不走 SAU 登录。手发时在浏览器打开创作者中心，用小红书 App 扫码即可。不要执行 `sau xiaohongshu login`。

## 发视频

先确认真实 mp4 已经放在 `publish/ep1-onsen-30s.mp4` 或 `publish/ep2-ramen-30s.mp4`。占位 txt 不能当视频传。

先发 ep1。四个平台都发完后，等到下一个自然日再发 ep2。不要同一天把两集都发出去，也不要用 Web 后台排期。

一个平台一条命令，等它结束再发下一个。不要并行开多条上传。命令都会真正提交，没有“只填表不发布”的开关。抖音发布中途如果要短信验证码，在这个终端里输入；验证码不要写进仓库。

### ep1

抖音。`--declaration` 必须是选项原文 `内容由AI生成`，中间没有空格。选不中这个声明时，命令会停住，不会继续点发布。

```bash
uv run sau douyin upload-video \
  --account cat-vlog \
  --headed \
  --file publish/ep1-onsen-30s.mp4 \
  --title "两只橘猫雪天泡温泉，太治愈了" \
  --desc "雪花落在温泉上，两只橘猫头顶小毛巾，一只闭眼享受，一只嫌水太烫。泡完这一池，烦恼也跟着化了。#治愈系 #橘猫 #AI猫咪vlog" \
  --tags "治愈系,橘猫,AI猫咪vlog" \
  --declaration "内容由AI生成"
```

`--desc` 是文案包正文全文，末尾已经有 `#治愈系 #橘猫 #AI猫咪vlog`。`--tags` 是同一组话题。当前抖音上传器会把 `--tags` 再写入描述框，话题会重复。要让发出去的描述和正文逐字相同，执行时去掉 `--tags`。

视频号。短标题用配置里的原文。当前上传器会去掉中文逗号，短标题框里实际是 `雪天泡温泉猫都羡慕了`（10 字）。视频标注会去选 `含AI生成内容`。请看着窗口，日志要出现「视频标注已选择：含AI生成内容」。如果出现「设置视频标注失败，跳过继续发布」，到视频号后台给这一条补上声明，不要把同一条再传一遍。

文案包这一条没有视频号标签，命令不传 `--tags`。

```bash
uv run sau tencent upload-video \
  --account cat-vlog \
  --headed \
  --file publish/ep1-onsen-30s.mp4 \
  --title "雪天泡温泉，猫都羡慕了" \
  --short-title "雪天泡温泉，猫都羡慕了" \
  --desc "雪花、蒸汽、两只橘猫。头顶小毛巾泡温泉，这才是冬天该有的样子。"
```

B 站。分区是生活·日常，`--tid 21`。这条命令没有 AI 声明参数，`biliup` 默认按自制投稿。投稿成功后立刻打开创作中心，创作声明选「含有AI生成内容」。不要改成转载。

```bash
uv run sau bilibili upload-video \
  --account cat-vlog \
  --file publish/ep1-onsen-30s.mp4 \
  --title "雪天泡温泉，两只橘猫的治愈日常" \
  --desc "第一集：雪天泡温泉。两只橘猫头顶小毛巾下水，一个闭眼享受，一个嫌水太烫。竖屏 30 秒，AI 生成。" \
  --tid 21 \
  --tags "治愈系,橘猫,猫咪,AI视频"
```

小红书用手发，见下一节。ep1 标题是「雪天泡温泉的两只橘猫」。正文整段粘贴：`下雪天最幸福的事，就是和好朋友一起泡温泉。两只橘猫头顶小毛巾，一个闭眼享受，一个被烫得张大嘴，暖乎乎的治愈 30 秒。#治愈系 #橘猫 #猫咪日常 #AI生成`。标签是这段末尾的话题：治愈系、橘猫、猫咪日常、AI生成。不要再加一套。

### ep2

隔一个自然日，把文件换成 `publish/ep2-ramen-30s.mp4`，再各发一次。

```bash
uv run sau douyin upload-video \
  --account cat-vlog \
  --headed \
  --file publish/ep2-ramen-30s.mp4 \
  --title "泡完温泉去吃拉面，猫生赢家" \
  --desc "温泉泡完，下一站深夜拉面馆。黄熊耳帽捧碗喝汤，绿贝雷帽挑起一大筷子面，半夜看饿了别怪我。#治愈系 #橘猫 #AI猫咪vlog" \
  --tags "治愈系,橘猫,AI猫咪vlog" \
  --declaration "内容由AI生成"
```

ep2 同样：`--desc` 末尾已经有 `#治愈系 #橘猫 #AI猫咪vlog`。要让描述逐字相同，执行时去掉 `--tags`。

```bash
uv run sau tencent upload-video \
  --account cat-vlog \
  --headed \
  --file publish/ep2-ramen-30s.mp4 \
  --title "深夜拉面，猫也懂享受" \
  --short-title "深夜拉面，猫也懂享受" \
  --desc "泡完温泉，吃碗热拉面。两只橘猫的深夜食堂，30 秒治愈。"
```

ep2 的视频号短标题去掉逗号后是 `深夜拉面猫也懂享受`（9 字）。同样确认日志里已经选上「含AI生成内容」。

```bash
uv run sau bilibili upload-video \
  --account cat-vlog \
  --file publish/ep2-ramen-30s.mp4 \
  --title "深夜拉面馆，泡完温泉吃碗热面" \
  --desc "第二集：深夜拉面馆。温泉之后来碗热拉面，黄熊耳帽捧碗喝汤，绿贝雷帽大口吃面。竖屏 30 秒，AI 生成。" \
  --tid 21 \
  --tags "治愈系,橘猫,拉面,AI视频"
```

小红书 ep2 标题是「深夜拉面馆的橘猫兄弟」。正文整段粘贴：`泡完温泉当然要吃碗热拉面。橘白猫捧碗喝汤，全橘猫挑起一大筷子面，深夜 30 秒，越看越饿。#治愈系 #橘猫 #深夜食堂 #AI生成`。标签是：治愈系、橘猫、深夜食堂、AI生成。

投稿成功后，同样在 B 站创作声明里选「含有AI生成内容」。

## 小红书用手发

不要执行 `sau xiaohongshu upload-video` 或 `sau xiaohongshu upload-note`。

当前小红书上传器在 `uploader/xiaohongshu_uploader/main.py` 的 `check_original_declaration` 里，会打开「添加内容类型声明」并点「来源转载」，原创视频也会被标成转载。这个发布工程不改那段逻辑，所以小红书整段都改用手发。

1. 浏览器打开 [小红书创作者中心](https://creator.xiaohongshu.com)，用小红书 App 扫码登录。
2. 发布视频，选择当天这一集的 mp4。
3. 标题、正文从 `config.yaml` 对应集、对应小红书一栏整段复制。ep1 标题是「雪天泡温泉的两只橘猫」，正文是「下雪天最幸福的事，就是和好朋友一起泡温泉。两只橘猫头顶小毛巾，一个闭眼享受，一个被烫得张大嘴，暖乎乎的治愈 30 秒。#治愈系 #橘猫 #猫咪日常 #AI生成」。ep2 标题是「深夜拉面馆的橘猫兄弟」，正文是「泡完温泉当然要吃碗热拉面。橘白猫捧碗喝汤，全橘猫挑起一大筷子面，深夜 30 秒，越看越饿。#治愈系 #橘猫 #深夜食堂 #AI生成」。话题已经写在正文末尾，不要再加一套。
4. 在发布页的内容声明里选「笔记含AI合成内容」。入口可能在「设置 → 内容类型声明」，也可能直接叫「笔记内容声明」。不要选「来源转载」或「内容为转载」。
5. 看清声明已经选中，再点发布。

## 每个平台都要有 AI 生成声明

发布页上的声明才算数。正文或简介里写了 AI，不能代替发布页上的选项。各平台按钮原文：

| 平台 | 发布页上要选中的原文 | 谁来选 |
| --- | --- | --- |
| 抖音 | 内容由AI生成 | 命令里的 `--declaration`。看着有头浏览器，确认日志已选中 |
| 视频号 | 含AI生成内容 | 上传器会点「视频标注」。选不中时它仍可能发出去，所以上面要求核对日志，漏了就去后台补 |
| B 站 | 含有AI生成内容 | 命令不会选。投稿后在创作声明里手选 |
| 小红书 | 笔记含AI合成内容 | 手发时自己勾。不要勾转载 |

## 必须人工完成的扫码

| 步骤 | 你要做的事 |
| --- | --- |
| `sau douyin login --account cat-vlog --headed` | 用抖音 App 扫浏览器里的二维码 |
| `sau tencent login --account cat-vlog --headed` | 用微信扫视频号登录二维码 |
| `sau bilibili login --account cat-vlog` | 用哔哩哔哩 App 扫终端二维码；显示不全就扫当前目录的 `qrcode.png` |
| 小红书创作者中心 | 用小红书 App 扫码。不要用 SAU 登录 |
| 抖音发布中途的短信验证 | 在运行命令的终端里输入验证码 |

Cookie 只留在这台 Mac 的 `cookies/`。不要拷到网盘，不要贴进聊天，不要提交。
