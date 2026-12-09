# 微缩海洋星球 · Miniature Ocean Planet

一颗可以在浏览器里把玩的低多边形三维海洋星球，单个 HTML 文件，基于 [Three.js](https://threejs.org/)。

**在线体验：<https://108634960-crypto.github.io/miniature-ocean-planet/>**

灵感来自 [whisper-creater/miniature-ocean-earth](https://github.com/whisper-creater/miniature-ocean-earth)。

## 玩法

- **太空视角**：拖动旋转，滚轮 / 双指缩放
- **投放鱼饵**：点击海面，鱼群会游过来围着鱼饵打转
- **潜入海中**：WASD 游动，Q 下潜、E 上浮，拖动环顾，Shift 加速（手机上有方向按钮）
- **跟随鲸鱼**：贴近观看鲸鱼跃出水面
- **昼夜变化**：自动或手动调整太阳方位，夜里村庄亮灯、灯塔扫光
- **新星球**：随机生成新的地形
- 鱼群数量 20–300、浪高、云层、海浪声

星球上还有帆船、灯塔、海鸥、珊瑚、海草和水下光纹。

## 本地运行

无需构建，直接用浏览器打开 `index.html`，或者：

```bash
python3 -m http.server 8000
```

然后访问 http://localhost:8000 。

## 部署

仓库自带 GitHub Pages 工作流（`.github/workflows/pages.yml`），推送到 `main` 后会自动发布。

## 许可

MIT
