# 超特写专辑猜谜

观察专辑封面的局部特写,从 3 个选项中选出正确专辑。

## 玩法

- 10 道题,每题 10 秒倒计时
- 难度递增:简单(2x)→ 普通(3x)→ 中等(5x)→ 困难(10x)
- 放大位置随机,避开封面标题文字
- 答错或超时即失败

## 技术栈

- 纯 HTML/CSS/JavaScript 单文件
- 16 张周杰伦录音室专辑封面
- 3D 圆柱体封面轮播首页(Originkit RoundCarousel 规格实现)
- SVG 倒计时圆环 + CSS 3D 变换

## 运行

直接用浏览器打开 `index.html`,或启动本地服务器:

```bash
python3 -m http.server 8080
# 访问 http://localhost:8080
```
