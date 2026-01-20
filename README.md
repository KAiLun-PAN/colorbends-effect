# ColorBends Effect

一个基于 Three.js 的流体色彩弯曲动效，支持鼠标交互、多色渐变、视差效果。

灵感来源：[ReactBits ColorBends](https://reactbits.dev/backgrounds/color-bends)

## 预览

![ColorBends Effect Preview](https://via.placeholder.com/800x400/1a1a2e/ffffff?text=ColorBends+Effect)

## 特性

- 🎨 **多色渐变** - 支持最多 8 种颜色的流体混合
- 🖱️ **鼠标交互** - 跟随鼠标移动产生动态效果
- 🔄 **自动旋转** - 可配置的自动旋转动画
- 📐 **视差效果** - 增强深度感的视差滚动
- 🎛️ **高度可配置** - 丰富的参数控制效果
- 🌐 **透明背景** - 可叠加在任何内容上
- 📱 **响应式** - 自动适应容器尺寸

## 配置参数

在 `index.html` 中找到 `CONFIG` 对象，可调整以下参数：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `colors` | Array | `["#ff5c7a", "#8a5cff", "#00ffd1"]` | 颜色数组（最多8个） |
| `rotation` | Number | `0` | 初始旋转角度（度） |
| `speed` | Number | `0.2` | 动画速度 |
| `scale` | Number | `1` | 整体缩放 |
| `frequency` | Number | `1` | 波纹频率 |
| `warpStrength` | Number | `1` | 扭曲强度 |
| `mouseInfluence` | Number | `1` | 鼠标影响强度 |
| `parallax` | Number | `0.5` | 视差效果强度 |
| `noise` | Number | `0.1` | 噪点强度 |
| `transparent` | Boolean | `true` | 是否透明背景 |
| `autoRotate` | Number | `0` | 自动旋转速度（度/秒） |

## 在 Framer 中使用

### 方法一：通过 GitHub Pages 嵌入

1. Fork 或 Clone 此仓库
2. 开启 GitHub Pages（Settings → Pages → Source: main branch）
3. 在 Framer 中添加 **Embed** 组件
4. 输入你的 GitHub Pages URL：`https://你的用户名.github.io/colorbends-effect/`

### 方法二：使用 iframe

在 Framer 的 Code Override 中：

```javascript
export function ColorBendsEmbed(): Override {
  return {
    src: "https://你的用户名.github.io/colorbends-effect/",
    style: {
      width: "100%",
      height: "100%",
      border: "none",
    },
  }
}
```

## 本地预览

直接用浏览器打开 `index.html` 文件即可预览效果。

## 技术栈

- [Three.js](https://threejs.org/) - WebGL 3D 渲染库
- GLSL - 着色器语言
- Vanilla JavaScript - 无框架依赖

## License

MIT License
