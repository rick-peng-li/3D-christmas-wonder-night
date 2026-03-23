# Christmas Gesture 3D Interactive Project (圣诞手势3D互动项目)

这是一个基于 Web 的 3D 粒子特效项目，结合了 Three.js 和 MediaPipe Hands 技术，实现通过手势控制圣诞树粒子效果的互动体验。

## 项目介绍

本项目创建了一个极具电影感的 3D 场景，主色调为哑光绿、金属金和圣诞红。场景中的粒子（球体、方块、照片卡片）可以根据用户的手势变换形态。

### 核心功能

1.  **3D 粒子系统**：
    *   **圣诞树形态 (Aggregated)**：所有元素聚合呈圆锥状圣诞树。
    *   **散开形态 (Dispersed)**：元素在空间中无序漂浮。
    *   **照片放大形态 (Photo Enlarge)**：选中一张照片放大，其余背景虚化。

2.  **手势控制 (MediaPipe)**：
    *   ✊ **握拳 (Fist)**：聚合为圣诞树。
    *   🖐 **张开手掌 (Open Palm)**：散开粒子。
    *   🤏 **捏合/抓取 (Pinch/Grab)**：抓取并放大照片。
    *   👋 **手部旋转**：在散开状态下旋转视角。

3.  **照片上传**：
    *   支持用户上传本地照片，照片将作为纹理贴在粒子卡片上。

## 技术栈

*   **HTML5 / CSS3 / JavaScript (ES6+)**
*   **Three.js** (3D 渲染引擎)
*   **MediaPipe Hands** (手势识别)
*   **Docker** (容器化部署)

## 启动指南

### 前置条件

*   安装 Docker 和 Docker Compose。
*   需要摄像头权限以进行手势识别。

### 启动命令

在项目根目录下运行以下命令：

```bash
docker-compose up -d --build
```

### 访问项目

启动成功后，打开浏览器访问：

http://localhost:3000

### 方式二：直接打开文件 (不推荐)

你可以直接在浏览器中双击打开 `frontend/index.html` 文件，或者将其拖入浏览器窗口。

**可能遇到的问题及解决方案：**

1.  **摄像头权限受限**：
    *   现代浏览器（如 Chrome）出于安全考虑，可能禁止在 `file://` 协议（直接打开文件）下访问摄像头。
    *   **表现**：页面加载后长时间停留在 "正在加载魔法..."，控制台报错 `NotAllowedError: Permission denied` 或类似错误。
    *   **解决**：建议使用方式一（Docker）或方式三（本地服务器）。

2.  **CORS 跨域错误**：
    *   如果脚本尝试加载本地资源，可能会因为浏览器的同源策略而失败。
    *   **表现**：控制台出现 `Access to script at '...' from origin 'null' has been blocked by CORS policy`。

### 方式三：使用简易本地服务器 (推荐开发者)

如果你安装了 VS Code，推荐安装 **Live Server** 插件：
1.  在 VS Code 中打开 `frontend/index.html`。
2.  点击右下角的 "Go Live" 按钮。
3.  浏览器会自动打开 `http://127.0.0.1:5500/frontend/index.html`，摄像头权限通常可以正常工作。

或者如果你有 Python 环境：
```bash
cd frontend
python -m http.server 3000
# 然后访问 http://localhost:3000
```

## 注意事项

*   首次加载 MediaPipe 模型可能需要几秒钟，请耐心等待。
*   请确保浏览器允许使用摄像头。
*   手势识别在光线充足的环境下效果最佳。
