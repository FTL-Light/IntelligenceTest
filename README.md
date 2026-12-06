# IntelligenceTest

用纯 SVG + CSS 动画实现的「黑洞吸积盘自行车赛」趣味可视化项目：一只鹈鹕、一只渡渡鸟和一只几维鸟各骑一辆自行车，在黑洞吸积盘的赛道上环行竞速。

## 效果预览

打开 `Xing4.1-Preview.html` 即可查看完整动画效果，无需任何构建工具或依赖。

![Accretion Disk GP](Xing4.1-Preview.html)

## 动画效果

- **三鸟竞速**：鹈鹕走最内圈（最快，约 3.1s/圈），渡渡鸟居中，几维鸟在外圈最慢。
- **真实吸积盘**：径向渐变还原了从白热内核 → 橙 → 暗红的外缘温度衰减；叠加高斯模糊光晕与左侧增亮的多普勒束流（Doppler beaming）。
- **引力透镜**：事件视界外围有明亮的光子环，以及被引力透镜掰到盘面上下的远端盘弧（Interstellar「Gargantua」式效果）。
- **细节动画**：车轮自转、车身颠簸起伏、气体漩涡环缓慢旋转。
- **无障碍**：所有动画均包裹在 `@media (prefers-reduced-motion: no-preference)` 中，尊重系统「减少动态效果」偏好。

## 技术要点

- 纯 SVG 绘制，无 JavaScript 动画逻辑，全部由 CSS 驱动：
  - `offset-path` + `offset-distance` 让三只鸟沿各自椭圆赛道环行。
  - `@keyframes` 驱动车轮旋转、车身颠簸与漩涡环转动。
- 单文件交付：`Xing4.1-Preview.html` 包含全部样式与图形，可直接双击在浏览器中打开。

## 目录结构

```
.
├── README.md               # 本文件
├── Xing4.1-Preview.html    # 动画主文件（纯 SVG + CSS，双击即开）
└── prompt.txt              # 原始需求描述
```
