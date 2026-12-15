# WHITE ALBUM 2 · 标题画面工坊

一个纯前端、单文件的《白色相簿2》风格标题画面生成器。上传任意照片后，可以在浏览器里完成裁切、调色、雪花与标题页元素叠加，并导出 PNG / JPG 图片。

主程序：[`white-album-2-title-studio.html`](white-album-2-title-studio.html)

效果示例：

![效果示例](white-album-2-title-studio-sample.png)

## 在线体验 / 本地使用

- **GitHub Pages**：仓库开启 Pages 后访问 `https://tnkzriku.github.io/WA2pic/`。
- **本地**：用 Chrome、Edge、Firefox 或 Safari 直接打开 `white-album-2-title-studio.html`。
- 页面不联网、不上传照片，全部计算在本地完成；官方透明 Logo 已内嵌在 HTML 中。

> 如果你把本页部署在仓库根目录并启用了 GitHub Pages，也可以把本 README 里的链接改成实际地址。

## 功能

- **上传照片**：点击、拖拽或直接粘贴剪贴板里的图片（JPG / PNG / WebP / GIF / BMP / AVIF）。
- **裁切**：5 档输出比例——`16:9`、`4:3`、`1:1`、`3:4`、`9:16`；在预览中拖动照片调整位置，滚轮缩放，双击复位，裁切自动铺满所选比例。
- **滤镜与氛围**：原图、初雪、雪夜、残照、胶片、黑白 6 种预设；可单独调整曝光、对比度、饱和度、色温、柔光、暗角、颗粒、雪花，并支持「换一场雪」。
- **标题页元素**：
  - 官方透明 Logo：可开关、可调宽度 / 纵向位置 / 发光 / 不透明度，可切换「原色 / 银白」两种样式，也可替换成自己的 Logo；
  - 菜单文字：可直接编辑，每行一项，输入 `---` 生成分隔线，空行生成间距；可关闭；
  - 页脚：可编辑文字并开关，默认 `©2010 Leaf/AQUAPLUS`，可换成日期或署名。
- **导出**：PNG / JPG，输出尺寸分别为：

  | 比例 | 尺寸 |
  | --- | --- |
  | 16:9 | 1920 × 1080 |
  | 4:3 | 1440 × 1080 |
  | 1:1 | 1080 × 1080 |
  | 3:4 | 1080 × 1440 |
  | 9:16 | 1080 × 1920 |

## 使用步骤

1. 打开 `white-album-2-title-studio.html`。
2. 上传一张照片（或把图片直接拖进页面）。
3. 在「图片」页签选择比例，拖动 / 滚轮调整构图；需要更精确时用放大滑块。
4. 在「滤镜」页签选择风格预设，或自己微调各项参数。
5. 在「标题」页签调整 Logo 样式、菜单文字、页脚，也可以直接关闭不想显示的元素。
6. 点击底部「保存 PNG」或「保存 JPG」，文件会下载到本地。

## 部署到 GitHub Pages

1. 新建一个仓库，把 `white-album-2-title-studio.html` 放到仓库根目录。
2. 可选：在仓库 `Settings → Pages` 中，选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`。
3. 保存后等待一分钟左右，访问 `https://<用户名>.github.io/<仓库名>/white-album-2-title-studio.html`。
4. 如果你更希望访问根路径，可以把 HTML 重命名为 `index.html`；或者把本 README 里的链接替换成实际页面地址。

这个页面只用到静态资源，不需要后端、构建步骤或任何额外依赖。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `white-album-2-title-studio.html` | 主程序，单文件应用（必需） |
| `README.md` | 本说明 |
| `white-album-2-title-studio-sample.png` | 效果示例图，仅作演示，可删除 |
| `_work/` | 构建源码与测试脚本，只有在你需要继续修改页面时才需要 |
| `_ref_wa2/` | 参考素材与测试图片，可删除 |

> 若要继续修改页面，源码位于 `_work/`：`template.html`、`styles.css`、`app.js` 和 `build.py`（构建需要 `_ref_wa2/logo_3x.png`）。修改后运行 `python _work/build.py` 重新生成 HTML。

## 版权与声明

- 本项目是非官方的同人工具，与 AQUAPLUS / Leaf 无关。
- 页面使用的 WHITE ALBUM 2 Logo 素材版权归 AQUAPLUS 所有，仅用于个人创作与学习；请勿用于商业用途或二次分发官方素材。
- 请仅对你拥有使用权的照片进行编辑；照片不会离开你的浏览器。
- 欢迎自行修改样式参数和默认值；如果公开分发，请保留本声明。
