# christmas-tree · v17.6

一个单文件、零依赖的圣诞树网页动画：旋转发光的针叶锥体、脉动灯串、挂饰、树顶星与飘雪。

## 预览

直接用浏览器打开 `index.html` 即可，无需构建、无需联网（不加载任何外部字体、脚本或图片）。

- 桌面：`index.html` 双击打开，或访问部署后的在线地址。
- 移动端：同一份文件自适应，支持触摸点击绽放雪花。

## 特性

- **纯 Canvas 手写渲染**：无 Three.js、无 CDN，单文件 1 个 HTML。
- **伪 3D 旋转**：针叶按螺旋 + 分层裙边分布，绕垂直轴缓慢旋转，靠 `sin` 深度做前后明暗与描边宽度区分。
- **呼吸灯串**：暖光灯串沿螺旋缠绕，相位错开形成流动感。
- **交互**：鼠标移动产生视差并让灯串呼吸；点击 / 触摸任意位置绽放金色雪花粒子。
- **自适应**：DPR 自适应、窗口缩放重建场景、`prefers-reduced-motion` 降低动效。

## 目录结构

```text
christmas-tree-v17.6/
├── index.html   # 全部页面结构、样式与脚本
└── README.md
```

## 本地使用

```bash
# 方式一：直接打开
start index.html

# 方式二：本地起个静态服务（可选）
python -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 部署到 GitHub Pages

1. 新建仓库并推送到 `main` 分支。
2. 仓库 **Settings → Pages**，Source 选择 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存。
3. 约 1 分钟后访问 `https://<用户名>.github.io/<仓库名>/`。

## License

MIT
