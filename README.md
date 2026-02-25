# 车企销量数据分析平台

这是一个用于分析和展示各车企销量数据的可视化平台，提供销量概览、月度对比、市场份额、趋势分析等功能。

## 快速开始（直接从GitHub部署）

您可以直接将代码推送到GitHub仓库，并通过GitHub Pages进行部署，无需在本地运行构建。

### 前提条件

- 已创建GitHub账号
- 已安装Git

### 部署步骤

1. **创建GitHub仓库**
   - 在GitHub上创建一个名为`carinfo`的新仓库

2. **推送代码到仓库**
   ```bash
   # 克隆当前代码（或者直接下载代码压缩包）
   git clone [当前代码仓库地址]
   cd carinfo
   
   # 添加您的GitHub仓库作为远程仓库
   git remote add origin https://github.com/[您的用户名]/carinfo.git
   
   # 推送代码到GitHub
   git add .
   git commit -m "Initial commit"
   git push -u origin main
   ```

3. **配置GitHub Pages**
   - 进入您的GitHub仓库页面
   - 点击顶部导航栏中的`Settings`
   - 在左侧菜单中选择`Pages`
   - 在`Build and deployment`部分：
     - 选择`Deploy from a branch`作为`Source`
     - 选择`main`作为`Branch`
     - 选择`/ (root)`作为`Folder`
     - 点击`Save`按钮
   - 等待几分钟，GitHub Pages会自动构建和部署您的网站

4. **访问您的网站**
   - 部署完成后，您可以通过`https://[您的用户名].github.io/carinfo/`访问您的网站

## 自动部署（可选）

如果您希望在每次推送代码后自动构建和部署，可以使用GitHub Actions：

1. 在仓库中创建`.github/workflows/deploy.yml`文件，内容如下：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: "20"
      - name: Install dependencies
        run: npm install
      - name: Build
        run: npm run build:github
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: "./dist"

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

2. 提交并推送这个文件到GitHub
3. 在GitHub仓库的`Settings` > `Pages`中，将`Source`更改为`GitHub Actions`
4. 现在，每次推送代码到`main`分支时，GitHub Actions会自动构建和部署您的网站

## 项目功能

- 📊 **销量概览**：展示年度总销量、月度平均销量和同比增长
- 📈 **月度销量对比**：比较不同车企的月度销量数据
- 🥧 **市场份额分析**：展示各车企的市场份额占比
- 📉 **销量趋势分析**：查看各车企销量的月度变化趋势
- 📊 **增长率分析**：分析各车企的同比和环比增长情况
- 📋 **厂商品牌销量明细**：详细展示各厂商旗下品牌的月度销量数据
- 🌓 **暗黑模式支持**：支持浅色和深色主题切换

## 技术栈

- React 18+
- TypeScript
- Tailwind CSS
- Recharts（数据可视化）
- Framer Motion（动画效果）
- React Router（路由）
- Vite（构建工具）

## 注意事项

- 网站部署后，可能需要等待几分钟才能正常访问
- 如果页面出现白屏或资源加载错误，请检查GitHub Pages的配置和仓库名称是否正确
- 数据为模拟数据，仅供演示使用