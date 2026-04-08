# XLSX → JSON 转换工具

一个简单易用的在线工具，用于将 Excel 文件（.xlsx、.xls、.csv）转换为结构化的 JSON 数据。

## 功能特性

- 📁 支持拖放文件上传
- 📊 支持多工作表解析
- 🔄 支持合并单元格处理
- 🎨 实时 JSON 语法高亮
- 🔍 支持 JSON 内容搜索
- 📋 一键复制 JSON 数据
- 💾 支持下载 JSON 文件

## 技术栈

- **前端**：HTML5、CSS3、JavaScript
- **Excel 解析**：[SheetJS (xlsx)](https://github.com/SheetJS/sheetjs)
- **本地开发**：Node.js + http-server

## 本地开发

### 1. 克隆项目

```bash
git clone <repository-url>
cd xlsx-json
```

### 2. 安装依赖

```bash
npm install
```

### 3. 启动本地服务器

```bash
npm start
```

服务器将在 `http://127.0.0.1:8080` 启动，自动打开浏览器。

## 部署到 GitHub Pages

### 步骤 1：创建 GitHub 仓库

1. 登录 [GitHub](https://github.com/)
2. 点击右上角的「+」按钮，选择「New repository」
3. 填写仓库名称（如 `xlsx-json`）
4. 选择「Public」（公开）
5. 点击「Create repository」

### 步骤 2：上传项目文件

#### 方法 A：通过 GitHub 网页上传

1. 进入创建的仓库
2. 点击「Add file」→「Upload files」
3. 拖拽 `xlsx-to-json.html` 文件到上传区域
4. 填写提交信息（如「Add XLSX to JSON converter」）
5. 点击「Commit changes」

#### 方法 B：通过 Git 命令行上传

```bash
# 初始化 Git 仓库
git init

# 添加文件
git add xlsx-to-json.html README.md

# 提交更改
git commit -m "Initial commit"

# 关联远程仓库
git remote add origin <repository-url>

# 推送代码
git push -u origin main
```

### 步骤 3：启用 GitHub Pages

1. 进入仓库的「Settings」页面
2. 点击左侧菜单中的「Pages」
3. 在「Source」部分，选择「main」分支
4. 点击「Save」
5. 等待几分钟，GitHub Pages 会生成访问 URL

### 步骤 4：访问部署后的网站

部署完成后，您可以通过以下 URL 访问您的工具：

```
https://<username>.github.io/<repository-name>/
```

例如：`https://yourusername.github.io/xlsx-json/`

## 注意事项

- **安全性**：所有文件处理都在浏览器本地进行，不会上传到服务器
- **文件大小**：由于浏览器内存限制，建议处理不超过 10MB 的 Excel 文件
- **兼容性**：支持 Chrome、Firefox、Safari、Edge 等现代浏览器

## 故障排除

### 本地打开 HTML 文件报错

如果直接通过文件系统打开 `xlsx-to-json.html`（使用 `file://` 协议），可能会遇到以下错误：

```
Unsafe attempt to load URL file:///... from frame with URL file:///...
```

**解决方案**：使用本地服务器运行（`npm start`）或部署到 GitHub Pages。

### GitHub Pages 部署后无法访问

- 确保仓库是公开的
- 检查 GitHub Pages 设置是否正确
- 等待几分钟让 GitHub Pages 完成部署
- 清除浏览器缓存后重试

## 贡献

欢迎提交 Issue 或 Pull Request 来改进这个工具！

## 许可证

MIT License
