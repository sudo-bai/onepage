# Onepage

一个简洁美观的浏览器新标签页扩展，基于 React + Vite + Tailwind CSS 构建。支持多搜索引擎切换、快捷方式管理、个性化壁纸等功能。

## ✨ 主要功能

* **多搜索引擎支持**：内置百度、Google、Bing，支持自定义搜索 URL。
* **智能搜索建议**：输入时自动提供搜索联想（基于 Bing API）。
* **快捷方式管理**：
  * 支持添加、编辑、删除快捷方式。
  * **拖拽排序**：长按或点击"管理"进入编辑模式，随意拖拽排列图标。
  * **图标获取**：自动获取网站 Favicon，支持上传本地图片作为自定义图标。
  * **右键菜单**：在图标上右键即可快速编辑或删除。
* **个性化壁纸**：
  * 默认极简背景。
  * **Bing 每日一图**：每天自动更新。
  * **自定义 API**：支持第三方随机图片 API。
  * **本地上传**：支持上传本地图片作为背景（使用浏览器缓存存储）。
* **精美 UI/UX**：
  * 响应式设计，适配桌面和移动端。
  * 流畅的动画效果（弹窗、菜单、加载）。
  * 优雅的时间与日期显示。
  * 毛玻璃（Backdrop Blur）视觉风格。

## 🛠️ 技术栈

* [React 19](https://react.dev/) — 用于构建用户界面的 JavaScript 库
* [Vite](https://vitejs.dev/) — 下一代前端构建工具
* [Tailwind CSS](https://tailwindcss.com/) — 实用优先的 CSS 框架
* [Lucide React](https://lucide.dev/) — 精美的图标库

## 🚀 本地开发

确保你的环境已安装 [Node.js](https://nodejs.org/) (推荐 v18+)。

1. 克隆项目：

   ```bash
   git clone https://github.com/sudo-bai/onepage.git
   cd onepage
   ```

2. 安装依赖：

   ```bash
   npm install
   ```

3. 启动开发服务器：

   ```bash
   npm run dev
   ```

   打开浏览器访问控制台显示的地址（通常是 http://localhost:5173）。

4. 构建生产版本：

   ```bash
   npm run build
   ```

   构建产物将输出到 dist 目录。

## 🔌 安装为浏览器扩展

构建后，`dist/` 目录即为完整的扩展目录：

1. 运行 `npm install && npm run build`
2. 打开浏览器的扩展管理页面（`chrome://extensions/` 或 `brave://extensions/`）
3. 开启右上角的"开发者模式"
4. 点击"加载已解压的扩展程序"，选择本项目的 `dist/` 目录
5. 打开新标签页即可使用

如需打包发布，可将 `dist/` 目录压缩为 ZIP：

```bash
cd dist && zip -r ../onepage-extension.zip . && cd ..
```

## 📖 使用说明

* **添加快捷方式**：点击右下角的"+"按钮，输入网站 URL 和标题。
* **切换搜索引擎**：点击搜索框左侧的搜索引擎图标，从下拉菜单中选择。
* **导出/导入备份**：点击右上角的设置图标，选择"导出备份"下载当前数据，或"导入备份"恢复之前的数据。

## 📁 项目结构

```
onepage/
├── extension/           # 扩展壳文件（manifest.json、options.html、style.css）
├── src/                 # React 源码
├── index.html           # Vite 入口 HTML
└── vite.config.js       # Vite 配置
```

## 📄 License

GNU General Public License v2.0
