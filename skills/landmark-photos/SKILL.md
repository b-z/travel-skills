---
name: landmark-photos
description: Find a classic, freely licensed photo for each sight on a trip (Wikipedia lead images and Wikimedia Commons), keep author/licence attribution, and lay them out as a grouped thumbnail wall — per route, per day or per city — as an HTML page, an embeddable fragment, a single PNG or a PDF. Use this whenever an itinerary or list of sights already exists in the conversation and the user wants to see what the places look like — "把景点照片列出来", "每条路线的代表景点配图", "景点小图", "show me photos of these places", "make a picture sheet of the stops" — even if they don't mention Wikimedia or skills. Choosing which sights to visit is out of scope; this skill illustrates a list that is already there.
license: MIT
compatibility: python3 (standard library only); network access to wikipedia.org and wikimedia.org; macOS sips or Pillow for resizing (optional); Google Chrome or Chromium for PNG/PDF.
---

# 景点代表照片

给会话里已有的景点清单配上"一眼认得出"的代表照片，按组（路线、天数、城市）排好，每张照片下面写景点名和一两句说明。照片全部来自 Wikimedia Commons 的自由授权图片，作者和许可会完整保留。

挑选去哪些景点不在这个技能里。

## 约定（行程网页都要做到）

1. **每张照片下面都有文字说明**：为什么推荐这里，或者这个景点是什么。写在 item 的 `desc`（一两句），读者不熟悉目的地时改用 `what` / `why` / `who` 三栏。只有名字和一行开放时间不算。
2. **景点名能点开谷歌地图**：脚本自动把名字做成 `https://www.google.com/maps/search/?api=1&query=…` 链接（手机上直接打开地图 app），搜索词用 `maps` → `wiki` 条目名 → `name`。中文名搜不准的写 `maps`。

用 `build` 出图墙、用 `assets` 自己排版，都要满足这两条；没写说明的景点脚本会在终端列出来。

## 工作流程

1. **把清单整理成 SPEC（JSON）。** 格式见 `references/spec.md`，示例见 `examples/uk-sights.json`（小图墙）和 `examples/oahu-annotated.json`（解说卡片）。要点：
   - 分组按读者做决定的方式来：比较路线方案时按方案分；几条方案共用的城市（比如首都）单独成一组放在最前，后面每组只列它独有的，避免同一张图出现五次。
   - `name` 用读者的语言；`note` 写一句对行程有用的话（几点开门、冬天看不到什么、要不要预约），不要写百科简介。
   - **每项都写 `desc`**：一两句，为什么推荐，或者它是什么、有什么看头。要具体（"弧形石板坡道，两侧彩色店面"），不要空泛的夸奖（"非常值得一去"），不要和 `note` 重复。
   - 需要定位的写 `maps`（谷歌地图搜索词，当地语言 + 城市名，如 `"桂浜 高知"`、`"Victoria Street Edinburgh"`）。`wiki` 写的是英文或当地语言条目名时可以不写，脚本会用条目名搜。照片来源是 `search` / `file`、或 `name` 是意译的中文名时一定要写。
   - 要不要分三栏解说：见下面「解说卡片」。
   - 照片来源三选一，优先级从高到低：`wiki`（英文维基条目名，条目首图通常就是最经典的角度）→ `search`（Commons 搜索词，条目首图不合适时用）→ `file`（指定 Commons 文件名）。
   - 日本、韩国、中国等地的小景点（町里的纪念馆、海岸、寺社）英文维基常常没有条目或没有首图：顶层写 `"wiki_lang": "ja"`（或 `ko`、`zh`），`wiki` 写当地语言的条目名，如 `"高知県立坂本龍馬記念館"`。
   - 找不到景点本身的自由授权照片、只能用旁边的东西代替时（纪念馆用门前的铜像、美术馆用它所在的海岸），给这一项写 `photo_note`，如 `"竜串海岸的砂岩，不是馆内"`。卡片和署名里都会写出来，读者不会以为照片就是那个地方。

2. **下载。**

   ```bash
   python3 "${CLAUDE_SKILL_DIR}/scripts/landmark_photos.py" fetch SPEC.json --out OUTDIR
   ```

   已下载的会跳过，可以反复运行。默认存成最长边 420px 的 JPEG，够小图墙用；照片要在网页上当大图（卡片顶部整宽、手机全屏宽）时加 `--max 960 --format webp`：清晰一倍，体积和 420px JPEG 差不多。改了 `--max` 或 `--format` 再跑会自动重新下载。维基的条目首图如果是地图、徽标或示意图（svg/png），脚本会自动改用 Commons 搜索。Wikimedia 会限流（HTTP 429），脚本会等待重试，所以几十张图要几分钟。不要并行跑多个下载。

3. **检查选图。** 用 Read 打开 `OUTDIR/contact.png`（检查页，带文件名和许可）。常见要换的：
   - 拍错了对象（一个人的特写、局部细节、艺术化处理过的照片、地图）；
   - 季节和行程差太多且会误导（例如冬天去的地方只有盛夏照片时，换不了就在页面上写一句"照片多是夏天拍的"）；
   - 许可后面有 ⚠ 的，确认是自由授权再用。

   换图：先看候选，再把挑中的文件名写进 `file`，然后 `fetch ... --refresh KEY` 重新下载。

   ```bash
   python3 "${CLAUDE_SKILL_DIR}/scripts/landmark_photos.py" candidates SPEC.json --out OUTDIR --keys KEY1 KEY2
   ```

   每个景点列出 Commons 搜索前 8 张照片（用这一项的 `search`，没有就用 `wiki` 或 `name` 当搜索词），终端里打印文件名、原图尺寸、许可，`OUTDIR/candidates.png` 是带编号的缩略图表，用 Read 打开挑。原图不到 960px 宽的尺寸标红，放大图会发虚。比反复改搜索词、一张张 fetch 快得多。

4. **生成。**

   ```bash
   python3 "${CLAUDE_SKILL_DIR}/scripts/landmark_photos.py" build SPEC.json --out OUTDIR --png --pdf
   ```

   - `gallery.html`：独立网页，图片用相对路径 `img/…`，要和 `img/` 文件夹一起发；加 `--embed` 则把图片内嵌成单个 HTML 文件。
   - `gallery.png`：一张长图，小图墙固定 5 列、解说卡片固定 3 列，底部列出每张照片的文件名、作者和许可。
   - `gallery.pdf`：A4，署名列表展开。
   - `--fragment`：`gallery.fragment.html` + `gallery.css`，嵌进已有网页用。

5. **交付。**
   - 放进 Artifact 网页：Artifact 的 CSP 不允许加载外部图片，所以不能直接引用 upload.wikimedia.org。把 `OUTDIR/img/*` 作为页面的附带文件一起发布（路径保持 `img/<文件名>`），或者用 `--embed` 内嵌。
   - 网页自己排版、照片要放进各自的卡片（比如行程网页里每个景点一张卡片）而不是一整面图墙时，用 `assets`：

     ```bash
     python3 "${CLAUDE_SKILL_DIR}/scripts/landmark_photos.py" assets SPEC.json --out OUTDIR
     ```

     得到 `assets.json`（每个 key 的 `src` 是 data URI，另有 `name`、`maps_url`、`note`、`desc`、`what`/`why`/`who`、`tags`、`photo_note`、`title`（作者 · 许可，放进 `<img title>`）、`credit`）和 `credits.fragment.html`（署名列表，放在页面末尾）。超过 12 MB 会提醒，Artifact 上限 16 MB。

     自己排版也要守上面的约定：名字套 `maps_url` 链接，下面放 `desc`（或三栏）。每张照片大致是这样：

     ```html
     <figure class="ph">
       <img src="{src}" alt="{name}" title="{title}" loading="lazy">
       <figcaption>
         <b><a href="{maps_url}" target="_blank" rel="noopener">{name}</a></b>
         <p>{desc}</p>
       </figcaption>
     </figure>
     ```

     行程正文、时间表里出现的地名也一样做成谷歌地图链接。
   - 图片、PDF：直接给文件。

## 解说卡片

只要有一项写了 `desc` 或三栏，整页就是卡片版式：照片下面是名字、`note`、小标签、`desc`、三栏。所以要写就每项都写。

一般每项一段 `desc` 就够。读者第一次去、对景点不熟（只看名字和照片不知道那是什么、值不值得去）时，改成 `tags` + `what` / `why` / `who` 三栏。所有项都不写说明时退回紧凑小图墙（名字 + 一行 `note`），只在用户明确只想看看长什么样时用。

| 字段 | 写什么 | 例子 |
|---|---|---|
| `tags` | 2–4 个短标签：时长、费用、要不要预约、开放时间、固定日子 | `["要预约", "$25/人", "周一二闭园"]` |
| `what`「是什么」 | 客观事实：它是什么、在哪、有多大多高多老。不写评价 | 火山口塌进海里形成的圆形海湾，湾里是珊瑚礁保护区。 |
| `why`「为什么去」 | 值得去的理由：能看到什么、和别处有什么不同、为什么放在这个时间 | Oahu 最容易上手的浮潜点：浪小、离岸近、鱼多。 |
| `who`「适合谁」 | 适合什么人；什么情况可以跳过；一句实用提醒 | 会一点游泳的人。对这个不感兴趣可以跳过，能省 45 分钟。 |

文案要短，每栏一两句，整张卡片在手机上不超过一屏。不要写百科简介，不要三栏互相重复，不要每栏都夸。

## 署名

这些照片大多是 CC BY / CC BY-SA，使用条件就是署名。生成的网页和 PDF 末尾有完整的署名列表（文件名链接、作者、许可），PNG 底部也有，交付时不要删掉。署名列表是脚本从 Commons 的元数据里取的，作者字段偶尔会很长，脚本会截断到 90 个字符。
