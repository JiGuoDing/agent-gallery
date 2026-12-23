# Agent Gallery

用 **MiniMax Code** 与其他 AI Agent 生成的可交互成果档案。每个作品都是一个独立、可直接打开的网页；存放在这里，方便回看、继续把玩，也方便分享。

**在线画廊** → https://jiguoding.github.io/agent-gallery/
**GitHub** → https://github.com/JiGuoDing/agent-gallery

---

## 作品

| # | 作品 | 类型 | 入口 |
| --- | --- | --- | --- |
| 01 | 金门大桥 · Golden Gate 3D | Three.js / WebGL / 单文件 | [在线](https://jiguoding.github.io/agent-gallery/golden-gate-bridge/) · [说明](golden-gate-bridge/README.md) |
| 02 | 栖霞山 · Qixia Shan 3D | Three.js / WebGL / 单文件 | [在线](https://jiguoding.github.io/agent-gallery/qixia-shan/) · [说明](qixia-shan/README.md) |
| 03 | 泰州 · Taizhou 3D 旅行景点导览 | Three.js / WebGL / 单文件 | [在线](https://jiguoding.github.io/agent-gallery/taizhou-guide/) · [说明](taizhou-guide/README.md) |

更多作品会继续加入。默认一屏一个，慢慢增加。

---

## 仓库结构

~~~
agent-gallery/
├── index.html                     # 画廊首页（Pages 入口）
├── golden-gate-bridge/
│   ├── index.html                 # 金门大桥单文件场景
│   └── README.md                  # 操作、技术与验证说明
├── qixia-shan/
│   ├── index.html                 # 栖霞山单文件场景
│   └── README.md                  # 操作、技术与验证说明
├── taizhou-guide/
│   ├── index.html                 # 泰州 3D 景点导览单文件（内嵌 20 张实拍照片）
│   └── README.md                  # 景点、数据与照片来源、验证说明
├── LICENSE
└── README.md
~~~

---

## 新增作品

1. **做一个独立入口。** 新建 `<slug>/index.html`，保证它只靠自身就能打开；若用了外部资源，一并放进该目录并改用相对路径。
2. **写一句说明。** 建议补充 `<slug>/README.md`，记录操作方式、依赖和已知限制。
3. **在首页加卡片。** 复制 `index.html` 里 `<article class="card">` 的结构，修改标题、描述、标签和链接；海报可以直接用 CSS/SVG，不依赖截图。
4. **推送。** 提交到 `main`，GitHub Pages（main 分支根目录）会重新发布。

约定：

- 每个作品一个文件夹，入口固定为 `index.html`；
- 单个 HTML 建议不超过 1 MB（GitHub 的 Contents API 限制；更大的资源拆成独立文件）。确需内嵌图片时可以略超，在项目说明里写明原因即可；
- 不要提交密钥、令牌、个人隐私数据；
- 外部库请带上许可证说明。

## 本地预览

画廊首页与作品都可以直接双击打开。若浏览器限制本地资源，可在仓库根目录运行：

~~~bash
python -m http.server 8000
~~~

然后访问 `http://localhost:8000/`。

## 许可

本仓库内容采用 MIT 许可证；单个作品若引用了第三方库，以该库自身许可证为准。金门大桥、栖霞山、泰州三个作品都内置 Three.js（MIT）；泰州导览另含 OpenStreetMap 地图数据（ODbL）与 Wikimedia Commons 照片（CC0 / CC BY / CC BY-SA，逐张标注）。
