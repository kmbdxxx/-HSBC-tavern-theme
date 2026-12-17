# HSBC Tavern Theme

Repository: https://github.com/kmbdxxx/-HSBC-tavern-theme

An unofficial skin for [SillyTavern](https://github.com/SillyTavern/SillyTavern) inspired by the HSBC UK mobile app.
It wraps SillyTavern in a banking-app style shell and keeps every native SillyTavern feature reachable.

> **Disclaimer**
> This is an unofficial, fan-made theme. It is not affiliated with, endorsed by, sponsored by or connected to HSBC Holdings plc
> or any HSBC group company. HSBC, the hexagon logo and the card names and designs are trademarks of their owners; no commercial use.
> The theme has **no real banking data and no banking functions**: it never connects to any bank. All balances, account numbers
> and cards shown are decorative, and nothing in it is financial information.
>
> **免责声明**：这是非官方的粉丝自制主题，与汇丰（HSBC Holdings plc 及其任何集团公司）没有任何关联，也未获其认可或赞助。
> HSBC、六边形标志以及卡片名称和图案归其所有者所有，不得用于商业用途。本主题**不含任何真实银行数据，也没有任何银行功能**，
> 不会连接任何银行；界面上的余额、账号和卡片全部只是装饰。

## Features

- **Pages**: Home (welcome screen, account tile with recent chats), Pay, Cards (personas as cards), Save & Invest (extensions),
  a Library drawer, and SillyTavern's own pages (Presets, API, Characters, World Info, Extensions, Backgrounds, Formatting,
  User settings, popups and toasts) restyled in one flat look. Phone (360-392 px) and desktop layouts.
- **Languages** for the theme's own text: English, 简体中文, 繁體中文, 粵語 (SillyTavern's interface keeps its own language setting).
- **Chat appearance**: line spacing, quoted-text colour and italic, hide avatars.
- **Custom CSS (HSBC)**: your own CSS, loaded after the skin. With "Prioritise my CSS automatically" (on by default) it wins without
  `!important` (added for you at load time; your stored text is unchanged).
- **Cards**: your own card picture, with a "Card overlay" choice (none / HSBC logo only / full marks).
- **Send feedback**: while a reply is generating the send arrow becomes a red stop circle (forwards to SillyTavern's own stop).
- **Enter key**: adds a new line by default; theme setting "Enter key sends message" sends on Enter.
- **Diagnostics**: "Check layout of this screen" (finds overlapping / cut-off parts, small buttons, low contrast and says whether the
  theme causes them) and "Copy diagnostics" (a short technical report for bug reports; no chats, names, keys or addresses).
- **Auto-rescue**: only while SillyTavern is loading, and only on evidence that the load is stuck, the theme turns itself off in the
  page and offers "Turn on again". URL switches: `?hsbc=off`, `?hsbc=reset`, `?hsbc=nocss` (see below).

All options live in **Extensions → HSBC UK Theme Settings**.

## Install

- SillyTavern → **Extensions** → **Install extension** → paste this repository's URL, or
- copy this folder to `SillyTavern/public/scripts/extensions/third-party/`.

Reload SillyTavern afterwards. If an older copy is installed under a different folder name (for example `tavern-test`), remove it
first so only one copy loads. Your theme preferences are kept.

Disable: Extensions → Manage extensions → switch the theme off and reload; SillyTavern's own look comes back unchanged.
The theme does not modify SillyTavern's files. While it is on it hides your SillyTavern Custom CSS theme; that returns when it is off.

## Compatibility

| | |
|---|---|
| SillyTavern | tested on 1.19-based builds (desktop and mobile browsers) |
| Browser / WebView | Chrome / WebView **86+** runs the theme; **105+** for the full look; **118+** for the Custom CSS (HSBC) box (it needs `@scope`) |
| TauriTavern | tested on the desktop app 2.5.x (Windows); Android only partly tested on a real phone. The red send circle follows several signals (generation events, `data-generating`, the native stop button, your tap). If something looks wrong, please report it with **Copy diagnostics** |
| QR assistant ([uhhhh15/QR](https://github.com/uhhhh15/QR)) | supported: its rocket button appears in the theme's input bar and opens the assistant menu |
| 砚台 · 界面整理 ([ayan-atelier/yantai-interface](https://github.com/ayan-atelier/yantai-interface)) | tested with 0.2.13 (SillyTavern 1.19 and TauriTavern 2.5 desktop). Its entry **界面整理** is on page 1 of the theme's chat tools sheet (the three-bar menu items are mirrored there). Its panels take the theme look, its folds on the Presets, User settings and Extensions pages work inside the theme pages, and hiding top buttons with it does not affect the theme. Its own texts stay in Chinese (the theme translates only its own text) |
| 砚台 · SillyTavern 伴侣 ([ayan-atelier/st-mate](https://github.com/ayan-atelier/st-mate)) and its family | tested with st-mate 0.9.101, 砚台 · 角色书架 1.5.13, 砚台 · 人设馆 1.2.10, 砚台 · 界面整理 0.2.13 (SillyTavern 1.19, phone widths 360-430 and desktop). st-mate's own panels (presets, API, character list + world books, its dialogs, its cards on the Extensions page, the 人设馆 workspace) keep st-mate's and your UI theme's look - colours, fonts and sizes as without this theme; on desktop they open below the theme's header across the window |
| RedBird Tools | use it **with its shell off**. Its shell is a second full-screen interface that covers the theme. On phones its name-line info (floor, time, tokens) is shown |
| claude-web | do not enable together with this theme (it is a second full-screen theme) |
| Other extensions | content that other extensions put inside SillyTavern's native name line, message buttons or native send form is replaced by the skin by design; their own windows keep their own look |
| Message Tree | a separate extension; this theme contains no Message Tree code |

## If the page will not open

The theme checks itself while SillyTavern loads. If the load is stuck (no loading progress for 30 s while the page is visible, the theme
cannot finish starting 30 s after SillyTavern is ready, the page froze for more than 10 s, the theme covers the screen, or it keeps
throwing errors), it **turns itself off** in the page, without a reload and without changing your settings, and shows a message. The next visit also starts
with the theme off, with a line in **Extensions**: "HSBC skin was turned off automatically" and a **Turn on again** button.
A slow load, or a visit you left or reloaded, never turns the theme off, and once SillyTavern is open the theme never turns itself off.

If you still cannot use SillyTavern, try these, in this order:

1. Add `?hsbc=off` to the address, for example `http://127.0.0.1:8000/?hsbc=off`, and open it. The theme stays off for this visit;
   it removes the parameter from the address at once, so a normal reload turns it on again. `?hsbc=reset` does the same and also
   clears only the automatic turn-off flags and counters; it never touches your pictures (welcome screen, cards) or preferences. `#hsbc=off` works too; `?hsbc=safe` is the same as `?hsbc=off`.
   `?hsbc=nocss` (or `#hsbc=nocss`) keeps the theme's scripts running but switches off ALL of its styling for this visit (its style sheet, its inline copy and your HSBC Custom CSS), so you see SillyTavern's own look; nothing is stored.
2. Open SillyTavern in a private / incognito window. The theme then starts without the data it keeps in your normal browser.
3. On the computer that runs the SillyTavern server, move the folder `-HSBC-tavern-theme` out of
   `SillyTavern\public\scripts\extensions\third-party\` (or, if it was installed only for your user, out of
   `SillyTavern\data\<user>\extensions\`), then reload the page. Move it back to use the theme again.
4. When the page works again, you can switch the theme off in **Extensions → Manage extensions**.

### 页面打不开时

主题在 SillyTavern 加载时会自我检查。如果加载确实卡住了（页面可见时 30 秒没有任何加载进展、SillyTavern 就绪 30 秒后主题仍未启动完成、
页面冻结超过 10 秒、主题挡住了屏幕，或者反复出错），它会在当前页面里**自动关闭**，不需要刷新，也不会修改你的设置，并弹出提示。下次打开时主题也会保持
关闭，在**扩展**页里显示“HSBC 主题已被自动关闭”和**重新开启**按钮。
加载慢、中途离开或刷新都不会让主题关闭；进入 SillyTavern 之后，主题也绝不会自动关闭。

如果仍然无法使用 SillyTavern，请按顺序尝试：

1. 在地址后面加上 `?hsbc=off`，例如 `http://127.0.0.1:8000/?hsbc=off`，然后打开。本次访问主题保持关闭；参数会立即从地址栏中移除，
   所以正常刷新后主题会重新开启。`?hsbc=reset` 效果相同，并且只清除自动关闭的标记和计数，
   绝不会动你的图片（欢迎页、卡片）或偏好设置。也可以用 `#hsbc=off`；`?hsbc=safe` 与 `?hsbc=off` 相同。
   `?hsbc=nocss`（或 `#hsbc=nocss`）：主题的脚本照常运行，但本次访问关闭它的全部样式（样式表、内联副本和你的 HSBC 自定义 CSS），页面显示 SillyTavern 自己的外观；不保存任何内容。
2. 用无痕 / 隐私窗口打开 SillyTavern。这样主题启动时不会读取你平时浏览器里保存的数据。
3. 在运行 SillyTavern 服务器的那台电脑上，把 `-HSBC-tavern-theme` 文件夹从
   `SillyTavern\public\scripts\extensions\third-party\` 移出去（如果只为你的用户安装，则在 `SillyTavern\data\<用户名>\extensions\`），
   然后刷新页面。想再用主题时把文件夹移回去即可。
4. 页面恢复正常后，可以在 **扩展 → 管理扩展** 里关闭主题。

## Customising

While the theme is on it replaces SillyTavern's look, so rules in SillyTavern's own **Custom CSS** and some **UI Theme** settings
(for example the quote colour) usually lose against it. Use these instead:

- **Extensions → HSBC UK Theme Settings → Chat appearance**: line spacing, quoted-text style, hide avatars.
- **Custom CSS (HSBC)** (same panel, *Edit custom CSS*): your CSS is loaded after the theme. Tick *Enable custom CSS*, paste, *Apply*.
  With *Prioritise my CSS automatically* (on by default) you can paste CSS as it is: the theme adds `!important` for you and puts
  it in its own cascade layer, so it wins over the skin (your text is stored unchanged). Turn the option off to get the plain behaviour,
  where a rule may need `!important` to win. It never applies to SillyTavern's popups or to this window, and it is not loaded when
  the theme is off (`?hsbc=off` or the automatic turn-off). Only paste CSS you trust.

```css
/* 1. More space between lines in messages */
#hsbc-uk-app #hsbc-chat-viewport > #chat > .mes > .mes_block > .mes_text { line-height: 1.8 !important; }

/* 2. Quoted text in dark green, not italic */
#hsbc-chat-viewport #chat .mes_text q { color: #2e7d32 !important; font-style: normal !important; }

/* 3. Larger message text on phones */
@media (max-width: 640px) {
  #hsbc-uk-app #hsbc-chat-viewport > #chat > .mes > .mes_block > .mes_text { font-size: 16px !important; }
}
```

### 自定义外观

主题开启时会替换 SillyTavern 的外观，所以 SillyTavern 自带的 **自定义 CSS** 和部分 **UI 主题** 设置（例如引用颜色）通常会被主题覆盖。请改用：

- **扩展 → HSBC UK Theme Settings → 聊天外观**：行距、引号内文字样式、隐藏头像。
- **自定义 CSS（HSBC）**（同一面板，点“编辑自定义 CSS”）：你的 CSS 在主题之后加载。勾选“启用自定义 CSS”，粘贴后点“应用”。
  开启“自动优先使用我的 CSS”（默认开启）时可以直接粘贴：主题会替你加上 `!important` 并放进单独的层级，所以会盖过主题样式
  （你保存的文字不会被改动）。关闭此选项则恢复普通行为，规则可能需要自己加 `!important` 才能生效。它不会作用于 SillyTavern 的弹窗和这个窗口本身；主题关闭时（`?hsbc=off` 或自动关闭）不会加载。只粘贴你信任的 CSS。

上面三个例子同样适用：1. 加大消息行距；2. 引号内文字改为深绿色、不斜体；3. 手机上放大消息文字。

With the automatic option on, the `!important` in the examples above is not needed.
自动优先选项开启时，上面例子里的 `!important` 可以省略。

## If a preset or add-on panel looks broken

Open **Extensions → HSBC UK Theme Settings → Diagnostics** and press **Check layout of this screen** (for a SillyTavern window, first
switch on *Diagnostics mode*: a small round button then appears that also works while the window is open). Then press **Copy diagnostics**
and send the copied text. It lists overlapping or cut-off parts, too-small or crowded buttons and low contrast, with the theme rules
involved and whether the theme causes them. It contains no chats, presets, names or addresses.

- TauriTavern: if the prompt list does not refresh after switching presets, turn OFF 柏宝箱 → 预设分组. (A TauriTavern / 柏宝箱 issue, not the theme: 柏宝箱 moves the list and TauriTavern's own refresh then fails.)
- The theme always gives way to add-ons: when another add-on folds the Presets panel (柏宝箱 预设界面折叠, 砚台 · 界面整理), the theme's own "Preset settings" row disappears and hides nothing; anything an add-on hides stays hidden.

### 预设或扩展面板显示错乱时

打开 **扩展 → HSBC UK Theme Settings → 诊断信息**，点 **检查此画面的排版**（如果问题出现在 SillyTavern 的弹窗里，先开启“诊断模式”：
会出现一个小圆按钮，弹窗打开时也能用）。然后点 **复制诊断信息**，把复制的文字发过来。里面列出重叠或被截断的部分、过小或挤在一起的按钮、
对比度过低的文字，以及相关的主题规则和是否由主题造成。不包含聊天、预设、名字或地址。

- TauriTavern：切换预设后提示词列表没有刷新时，请关闭 柏宝箱 → 预设分组。（这是 TauriTavern 和柏宝箱之间的问题，不是主题造成的：柏宝箱移动了列表，TauriTavern 自己的刷新随之失败。）
- 主题始终让位于扩展：其他扩展折叠预设面板时（柏宝箱 预设界面折叠、砚台 · 界面整理），主题自己的「预设设置」行会消失，也不再隐藏任何内容；扩展隐藏的内容保持隐藏。

## Known limitations

- Card pictures are stored in the browser (about 5 MB per site). When it is full, the theme shows a message and keeps the last saved picture.
- Text or watermarks that are part of your own picture cannot be removed by the theme; "Card overlay" only adds or hides the theme's marks.
- Other extensions' own windows keep their own look, so they may look different from the theme; content they place inside the native parts the skin replaces (see Compatibility) is not shown.
- If the theme gets in the way, the address switches `?hsbc=off`, `?hsbc=safe`, `?hsbc=reset` and `?hsbc=nocss` help (see "If the page will not open").
- The language option translates only the theme's own text, never SillyTavern's interface (set that in User Settings → Language).
- Developer debug panel: off by default; it only appears when the `localStorage` key `hsbc-tavern.debug` is `1`.

## Changelog

### 1.1.70

- Night mode (beta): Settings -> Night mode.

### 1.1.69

- 砚台 · SillyTavern 伴侣 (st-mate): its panels no longer take the theme's grey and black. The theme pins SillyTavern's colour variables for its own look, and st-mate and the UI themes it ships (浅昼, 静夜, 观月札记) build their colours from them; inside st-mate's own panels (presets, API, character list + world books, dialogs, its cards on the Extensions page) and the 砚台 · 人设馆 workspace your UI theme's colours now apply again, and the theme's own rules (fonts, buttons, sizes) stay out of them. The serif text some users saw comes from the 观月札记 UI theme itself, with or without this theme.
- On desktop (wider than 1000 px) st-mate's panels opened outside the window (the theme moves SillyTavern's chat column out of view, and st-mate lines its panels up with it). They now open below the theme's header across the window.
- Extensions → HSBC UK Theme Settings → Skin storage: a new line tells whether the home page balance card is shown, hidden because a chat is open, or was closed with × (it never shows the amount). Closing the card with × used to be permanent; **Show the account card again** brings it back.
- The balance card's × now hides it only until SillyTavern / TauriTavern is opened again (it used to hide it for good). A card closed with an older version comes back by itself.
- The balance card is also shown when the browser storage is full.
- Deleting a message that has several replies: SillyTavern's two buttons (Delete Swipe / Delete Message) now say what they do. The red button is **Delete this reply only** (the other replies stay); the white one is **Delete the whole message (all replies)**, and one line under the question says the same. Only the labels change; what each button does is SillyTavern's.
- On phones st-mate's panels covered the lower half of the theme's header, and its API and presets panels could not be closed (they have no × of their own; without the theme they close from SillyTavern's top bar icon, which the theme replaces). They now open below the header, and while one is open, a tap on the header closes it.
- When the browser storage is full, the message's **Skin storage** button now also scrolls to the row when the Extensions page is slow to settle (many add-ons re-sorting it).
- 砚台 · SillyTavern 伴侣（st-mate）：它的面板不再被主题染成灰黑色。主题为了自己的外观固定了酒馆的颜色变量，而 st-mate 和它自带的界面主题（浅昼、静夜、观月札记）都是从这些变量算出自己的颜色；现在在 st-mate 自己的面板（预设、API、角色名录 + 世界书、弹窗、扩展页里它的卡片）和砚台 · 人设馆的工作区里，重新使用你的界面主题颜色，主题自己的规则（字体、按钮、尺寸）也不再进入这些面板。有些人看到的宋体字来自「观月札记」界面主题本身，与是否使用本主题无关。
- 电脑上（宽度超过 1000 px）st-mate 的面板会开到窗口外面（主题把酒馆的聊天栏移出了可视区域，而 st-mate 按它来对齐面板）。现在它们在主题顶栏下方、横跨整个窗口打开。
- 扩展 → HSBC UK Theme Settings →「皮肤存储空间」新增一行：显示首页余额卡片是正在显示、因为打开了聊天而隐藏，还是被 × 关掉了（不会显示金额）。以前用 × 关掉卡片后就再也找不回来；现在可以点「重新显示账户卡片」恢复。
- 手机上 st-mate 的面板会盖住主题顶栏的下半截，而且 API 和预设面板关不掉（它们本来就没有 ×，不开主题时是点酒馆顶栏上的图标来关，而主题换掉了那条顶栏）。现在面板从顶栏下方开始，面板开着时点一下顶栏就能关掉。
- 余额卡片的 × 现在只隐藏到下次打开酒馆 / TT 为止（以前是永久隐藏）。用旧版本关掉的卡片会自动回来。
- 浏览器存储已满时，余额卡片也会照常显示。
- 删除有多条回复的消息时，酒馆的两个按钮（删除备选回复 / 删除消息）现在写清楚了作用：红色是「只删除这条回复」（其他回复保留），白色是「删除整条消息（全部回复）」，问题下方还有一行说明。只改了文字，按钮的作用还是酒馆原来的。
- 浏览器存储已满时，提示里的「皮肤存储空间」按钮在扩展页加载较慢（很多扩展在重新排序）时也能滚动到那一行。

### 1.1.68

- Card pictures no longer fill the browser storage. They used to be kept inside the theme's preferences in localStorage (about 5 MB per site, shared with every add-on); a few cards could fill it, and then other add-ons and the theme could no longer save. Pictures now live in the browser's picture database (IndexedDB) and the preferences keep only a small link (a few KB).
- The move happens by itself on the first load and is safe: the complete old preferences are first copied to the picture database as a backup, every picture is checked after it is copied, and only then is the smaller version saved. If anything goes wrong nothing is changed and the theme tries again on the next load (up to 3 times). Pictures are moved as they are, so cards look exactly the same.
- New card pictures are made smaller when you add them (longest side 1080 px, WebP), never larger than the file you picked.
- Extensions → HSBC UK Theme Settings → **Skin storage** shows how much the theme uses, the largest items, **Optimize images** (makes stored pictures smaller and removes pictures no card uses) and **Remove old backup**. The backup is never removed by itself; after 30 days the row says it can go.
- If the browser storage is full when you change something, the change is undone and one message appears with a button to Skin storage.
- If a browser does not allow the picture database (some private modes), pictures are made smaller and stay where they were; Skin storage says so.
- After the move, older theme versions (1.1.67 and before) show the default card art instead of your pictures. `?hsbc=reset` does not touch pictures, the backup or preferences.
- 卡片图片不再占满浏览器存储。以前它们存在皮肤偏好设置里（localStorage，每个网站约 5 MB，所有扩展共用），几张卡片就可能占满，之后其他扩展和皮肤都无法保存。现在图片存放在浏览器的图片数据库（IndexedDB）里，偏好设置里只保留一个小链接（几 KB）。
- 迁移会在第一次加载时自动进行，而且是安全的：先把完整的旧偏好设置复制到图片数据库作为备份，每张图片复制后都会核对，全部无误后才保存缩小后的设置。任何一步出错都不会做任何更改，下次加载时再试（最多 3 次）。图片原样搬移，卡片外观完全不变。
- 新加入的卡片图片会自动缩小（最长边 1080 px，WebP），不会比你选的原文件更大。
- 扩展 → HSBC UK Theme Settings →「皮肤存储空间」：显示皮肤占用多少、占用最多的项目，以及「优化图片」（缩小已存的图片，并删除没有卡片在用的图片）和「删除旧备份」。备份不会被自动删除；超过 30 天后这一行会提示可以删除。
- 修改设置时如果浏览器存储已满，这次修改会被撤销，并只弹出一条提示，带一个打开「皮肤存储空间」的按钮。
- 如果浏览器不允许使用图片数据库（部分无痕模式），图片会缩小后留在原处，「皮肤存储空间」里会说明。
- 迁移之后，旧版皮肤（1.1.67 及更早）会显示默认卡面，而不是你的图片。`?hsbc=reset` 不会动图片、备份和偏好设置。

### 1.1.67

- Faster: tapping a prompt's on/off switch, opening a prompt group and switching presets cause much less style work. Rules that looked at the whole page ("does this panel contain X") now use a marker class that the theme keeps up to date, or look only at the element itself. The same is done for the quick-reply editor and RedBird Tools' world-info rules while the theme is on (given back when it is switched off). Nothing looks different.
- 更快：点提示词开关、展开提示词分组、切换预设时，样式计算少了很多。原先“这个面板里有没有某个东西”这类要查整页的规则，现在改为皮肤自己维护的标记 class，或只看元素本身。皮肤开启时对快速回复编辑器和 RedBird Tools 的世界书规则也做了同样处理（关闭皮肤时还原）。外观没有任何变化。

### 1.1.66

- Preset entry editor: the small grey headings "Placement" and "Prompt" are gone, because the field right below already says the same. "Basics" stays.
- 预设条目编辑器：去掉了灰色小标题「位置」和「提示词」，因为紧下面的字段标签已经是同样的字。「基本」保留。

### 1.1.65

- The preset entry editor ("Edit" a prompt, or a new prompt) now looks like the rest of the app. On phones it opens as a full-height sheet under the top bar, with the title and close button at the top and Reset and Save always visible at the bottom, also while typing. Fields are grouped under small headings (Basics, Placement, Prompt), and boxes are 48 px tall with clear labels. The trigger list shows four rows, with picked rows tinted and marked in red. The prompt editor is one rounded box. "Fields (JSON)" opens from a plain row. On computers it is a centred dialog. Every control works as before.
- 柏宝箱's optional prompt editor (when switched on) is now readable in this editor: a white box with dark text.
- 预设条目编辑器（编辑提示词或新建提示词）现在和应用其他页面风格一致。手机上以全高页面显示在顶栏下方：标题和关闭按钮在上方，重置和保存始终显示在底部，打字时也不会被遮住。字段分为几组并配有小标题（基本、位置、提示词），输入框高 48 px，标签清晰。触发器列表显示四行，选中的行带浅红底色和红色标记。提示词编辑器为一个圆角框。「字段 (JSON)」从一个简洁的行展开。电脑上为居中的对话框。所有控件的功能不变。
- 柏宝箱的提示词编辑器（开启时）在这个编辑器里现在清晰可读：白底深色文字。

### 1.1.64

- Phones and narrow windows (up to 1000 px): every message now uses the full chat width. Before, short or narrow messages (a short line of yours, a small status block, a reply that had only just started streaming) were shrunk to their content, with a short header and divider. Wider windows are unchanged.
- Faster: the theme's style sheet was active twice (once as a file, once inline); the file copy is now switched off once the inline copy is in place, which cuts style work by about 30% (tapping prompt switches, opening groups, switching presets).
- `?hsbc=nocss` now really switches off all of the theme's styling for that visit while its scripts keep running.
- 手机和窄窗口（1000 px 及以下）：每条消息都占满聊天区宽度。之前较短或较窄的消息（你的短句、小状态块、刚开始流式输出的回复）会缩到内容宽度，标题行和分隔线也变短。宽窗口不变。
- 更流畅：主题样式表之前同时生效了两份（文件一份、内联一份）；现在内联那份就位后会停用文件那份，样式计算约少 30%（切换提示词开关、展开分组、切换预设）。
- `?hsbc=nocss` 现在会真正关闭本次访问中主题的全部样式，脚本照常运行。

### 1.1.63

- The theme now always gives way to add-ons: its own "Preset settings" fold disappears (and hides nothing) whenever another add-on folds the Presets panel (柏宝箱 预设界面折叠, 砚台 · 界面整理), also when you switch that add-on's fold on or off while the page is open; anything SillyTavern, TauriTavern or an add-on hides inside theme pages stays hidden (for example empty character descriptions and the per-section import/export buttons of Advanced Formatting were shown before). With RedBird Tools "look" on, its small headings on the Presets page get their space back (they sat on the first row before) and use the theme grey. Troubleshooting note for TauriTavern + 柏宝箱 预设分组.
- 主题始终让位于扩展：其他扩展折叠预设面板时（柏宝箱 预设界面折叠、砚台 · 界面整理），主题自己的「预设设置」折叠行会消失，也不再隐藏任何内容；页面打开时切换扩展的折叠开关也会立即生效。SillyTavern、TauriTavern 或扩展隐藏的内容在主题页面里保持隐藏（之前会显示空的角色描述、高级格式里各部分的导入/导出按钮）。开启 RedBird Tools 的外观（look）时，它在预设页的小标题重新有了自己的位置（之前压在第一行上），并改用主题的灰色。新增 TauriTavern + 柏宝箱 预设分组的故障排除说明。

### 1.1.62

- Compatibility with 砚台 · 界面整理 (0.2.13): its panels (界面整理, version dialog) use the theme look on phones and desktop; its fold rows on the Presets and User settings pages look like theme rows; folds it closes stay closed inside the theme pages (before, some rows stayed visible); its settings buttons on the Extensions page no longer run past the edge on phones; its notices show above its panel instead of behind it; its "More tools" row in the chat tools sheet keeps the sheet open and keeps its place in favourites.
- 兼容砚台 · 界面整理（0.2.13）：它的面板（界面整理、版本窗口）在手机和电脑上都使用主题外观；预设页和用户设置页的折叠行与主题一致；它收起的内容在主题页面里不再露出来；扩展页里它的设置按钮在手机上不再超出边缘；它的提示显示在面板上方，不再被面板挡住；聊天工具表里它的「更多工具」点了以后表单不会关闭，收藏和排序也不会丢。

### 1.1.61

- Speed on slow phones: typing in the chat box no longer wakes every page-wide typing listener of other extensions on each key (they get the native box's combined update, as before); while a reply streams in, the theme no longer re-checks its translated texts on every token and measures the swipe arrow gap about once a second instead of continuously.
- 手机流畅度：在聊天框打字时，不再每按一个键都触发其他扩展的全页面输入监听（它们照旧收到原生输入框的合并更新）；回复生成过程中，主题不再每来一个字就重新检查一遍界面翻译，滑动箭头的间距约每秒量一次，不再连续测量。

### 1.1.60

- Phones, World Info entry editor: the content field no longer has a large blank area above the text; label, token count and the expand button share one row, and the text sits in one bordered box with its toolbar (TauriTavern) on top. The 柏宝箱 "More settings" row of an entry looks like the other folding rows (left aligned, grey arrow, hairlines).
- Presets page: the hidden 酒馆盒子 "(续)" group headers no longer flash for a moment when a group is opened or closed or a prompt is switched.
- 手机世界书条目编辑：「内容」上方不再有一大块空白；标签、词符数和放大按钮在同一行，文字放在带边框的框里，TauriTavern 的工具栏在框的顶部。柏宝箱的「更多设置」行与其他折叠行一致（左对齐、灰色箭头、细分隔线）。
- 预设页：开关分组或条目时，被隐藏的酒馆盒子「（续）」分组标题不再闪现。

### 1.1.59

- Prompt list: a copy button on each prompt puts a copy right below it (same on/off state and group), ready to edit.
- Prompt editor: tidier layout (fields in a grid, one column on phones where needed), a tall prompt box you can drag taller, the JSON fields section below it with its own space.
- Phones: TauriTavern's agent button sits in the preset button row instead of a line of its own.
- 提示词列表：每个条目新增「复制」按钮，复制的条目紧接在原条目下方（开关状态和分组相同），可直接编辑。
- 提示词编辑窗口：重新排版（字段整齐排列，手机上需要时单列）；提示词框更大，右下角可拖动拉高；「字段（JSON）」在下方独立显示。
- 手机：TauriTavern 的 Agent 按钮移到预设按钮那一排，不再单独占一行。

### 1.1.58

- Presets page looks the same with 柏宝箱 "预设界面折叠" ON or OFF: with it OFF the theme adds its own "Preset settings" row that folds the settings (collapsed by default, remembers your choice); with it ON, 柏宝箱's row and settings use the same cards and rows, and its group list uses the same prompt-list look (grey icons, red-on switches).
- 预设页在柏宝箱「预设界面折叠」开或关时看起来一样：关闭时由主题提供「预设设置」折叠行（默认收起，记住你的选择）；打开时柏宝箱的折叠行和设置使用相同的卡片和行样式，它的分组列表也使用同样的提示词列表外观（灰色图标、红色开关）。

### 1.1.57

- Presets, 酒馆盒子 groups on TauriTavern: a group split by TauriTavern's Agent rows (Agent System Prompt / Agent Task) no longer shows a second "（续）" header; the first header already controls the whole group. Display only.
- 预设页酒馆盒子分组（TauriTavern）：被 TT 的 Agent 行（Agent System Prompt / Agent Task）切开的分组不再出现第二个「（续）」标题；第一个标题本来就控制整个分组。只影响显示。

### 1.1.56

- Sliders: one lighter look everywhere the theme styles a slider (Presets, User settings, World Info, talkativeness): a 2 px grey track with the red filled part and a small 8x20 red rectangular handle; the grab area stays 32 px high (40 px on phones); grey when disabled.
- 滑块：主题样式的所有滑块（预设、用户设置、世界书、健谈度）统一为更轻的样式：2 px 灰色轨道加红色已选部分、8x20 的红色方形滑块；可拖动区域仍有 32 px 高（手机 40 px）；禁用时为灰色。

### 1.1.55

- Presets page redesigned for 柏宝箱 "预设界面折叠" OFF (the folded layout is unchanged): white section cards with hairline rows; single-value settings show the label left and the value right; sliders and long controls take the full width; hints are grey (red only for warnings); checkboxes line up with their text; one grey style for info / help / reset icons; drawn chevrons on the collapsible rows; header buttons 36x36; desktop column capped at 1040 px.
- Prompt list: one row height, no striping, red-on group switches (酒馆盒子), grey 36 px icon buttons; collapsing a 酒馆盒子 group works again. TauriTavern's request-parameter manager fitted.
- 预设页（柏宝箱「预设界面折叠」关闭时；折叠时的样子不变）重新设计：白色分区卡片、细线分行；单值设置标签在左、数值在右，滑块和长控件占整行；说明文字为灰色（只有警告是红色）；复选框与文字对齐；信息/帮助/移除图标统一为灰色；折叠行使用绘制的箭头；顶部按钮 36x36；桌面内容宽度上限 1040 px。
- 提示词列表：统一行高、无条纹、酒馆盒子分组开关红色为开、图标按钮灰色 36 px；酒馆盒子分组可以正常折叠。适配 TauriTavern 的请求参数管理。

### 1.1.54

- Preset guard (Settings → Chat input → "Protect Chat Completion presets from becoming empty", on by default): SillyTavern renames a Chat Completion preset in three steps, and if the last one is cut off the new preset keeps only its extension data, so switching to it changes nothing. The theme now keeps a copy of the preset before the rename (also across a page reload) and puts the content back if needed. On load it warns once about presets that contain no prompts, and when you switch to one.
- 预设保护（设置 → 聊天输入 →「防止对话补全预设变成空壳」，默认开启）：ST 给对话补全预设改名分三步，最后一步被打断时新预设只剩扩展数据，切换过去什么都不变。现在改名前会先留一份副本（刷新页面后也在），需要时自动补回。加载时会提醒一次哪些预设没有提示词，切换到空壳预设时也会提醒。

### 1.1.53

- Long chats: messages away from the screen are no longer laid out or painted (Settings → Chat input → "Long chats: draw only messages on screen", on by default). Opening a chat of very long messages is about 20-30% faster on a slow phone; scrolling and the scrollbar stay as before. Steps aside when the 柏宝箱 (BaiBai Toolkit) long-chat option is already active.
- 长聊天：屏幕外的楼层不再排版和绘制（设置 → 聊天输入 →「长聊天：只绘制屏幕上的楼层」，默认开启）。慢手机上打开超长楼层的聊天快约 20–30%，滚动和滚动条不变。柏宝箱的长聊天优化已生效时自动让位。

### 1.1.52 (release; since 1.1.47)

- Summary of 1.1.48-1.1.52: TauriTavern fixes (Extensions page, Settings switches, Sync dialog), phone fixes (pop-up button rows, Backgrounds buttons, Manage extensions rows, notifications at the top), desktop chat without the grey strip under the top bar, and the real theme version in the Library.
- 摘要（1.1.48-1.1.52）：TauriTavern 修复（扩展页、设置开关、同步窗口）；手机修复（弹窗按钮行、背景页按钮、管理扩展列表、通知显示在顶部）；电脑端聊天区顶部不再有灰条；服务目录显示主题的真实版本号。
- Library: the version line above Log off now shows the theme's own version (from its manifest) instead of a made-up build number; the word "Version" follows the theme language.

### 1.1.51

- Desktop chat: the white chat area now starts right under the top bar (no grey strip above it); messages stay where they were and scroll under the top bar.

### 1.1.50

- Manage extensions: the "Update available" button only shows when an update really exists (it showed on every row). On phones, extension names use up to two lines and the version is shown under the name.
- Phone: the Close / Cancel row of every pop-up window is centred again (it was shifted to the left); Backgrounds buttons are icon-only squares, like in SillyTavern.

### 1.1.49

- TauriTavern Settings window: the on/off switches are whole again (the knob stays inside the track; red = on, grey = off) and the window is no longer cut off at the right.

### 1.1.48

- TauriTavern fixes: a click on an empty area no longer blanks the Extensions page or hides Global Settings on the Cards page; checked boxes on Security and fraud have one red; the Sync dialog on phones is centred with normal-size buttons; the Backgrounds "New folder" button fits its label.
- Phone: notifications appear at the top of the screen, without another add-on's icon over the title; the persona action buttons line up in both columns.

### 1.1.47

- Cards page: new "Locked characters (N)" section below Global Settings. It lists the characters and groups the selected persona is locked to, and shows whether the persona is locked to the current chat and whether it is the default persona. Read-only, collapsed by default, updates when you switch persona or lock / unlock with SillyTavern's own buttons.

### 1.1.46

- New colour field in the settings (colour swatch + hex code box + Reset), now used for the quoted-text colour. Codes like `#fff`, `fff` or `#FFFFFF` work; an invalid code is marked red and not applied.
- New "Message text colour" in Chat appearance: Default (skin), any colour, or three quick colours (soft white, light grey, warm). It changes only plain message text; quotes, links and blocks with their own colour keep theirs. A small note appears when the colour has low contrast with the background. "Restore defaults" clears it.

### 1.1.45

- Fix: a settings group header needed two taps to open (the first tap opened it and closed it again).

### 1.1.44

- Theme settings are now collapsible groups (Language, Chat appearance, Chat input, Pictures, Custom CSS, Diagnostics & repair); open / closed is remembered in this browser.
- New Font setting in Chat appearance: chat messages only or the whole app, Default / system sans-serif / serif / monospace / any installed font, text size (12-24 px for messages, 85-130 % for the whole app). Replaces the old "Use custom font" switch (its choice is kept).
- Custom CSS (HSBC): font-family / font-size / font on html, body, :root or * now apply to the whole app (icons keep their font); a font set on .mes_text now reaches the whole message text.

### 1.1.43

- Checkboxes in the Custom CSS (HSBC) window and the theme settings: one clean box (white with a light border; checked = red with a white tick), no double frame.

### 1.1.42 (since 1.1.29)

- Auto-rescue: if loading is clearly stuck, the theme switches itself off for that page and shows "Turn on again"; `?hsbc=off`, `?hsbc=reset` and `?hsbc=nocss` URL switches. Once SillyTavern is open it never switches itself off.
- `?hsbc=reset` clears only the auto-off flags; your pictures and preferences are kept.
- Chat appearance settings (line spacing, quoted-text style, hide avatars) and a Custom CSS (HSBC) window whose CSS wins over the skin automatically.
- Cards: your own picture is shown alone, with a "Card overlay" choice and Replace / Remove buttons; a full browser storage shows a message instead of losing the saved picture.
- "Copy diagnostics" and "Check layout of this screen" for bug reports.
- The theme never deletes or rewrites your own Custom CSS text.
- Fixed: a blank screen after pressing Enter on the welcome screen, and the welcome card that did not appear; a "Loading chat…" line shows while a slow chat opens.
- Red send circle works with TauriTavern and when the native stop button is hidden; it no longer gets stuck.
- Compatibility: QR assistant rocket button in the input bar, RedBird Tools name-line info on phones, other extensions' items in the chat area are no longer hidden.
- Fixed: the setting "Enter key sends message" did nothing when switched on.

## License

MIT - see [LICENSE](LICENSE).
