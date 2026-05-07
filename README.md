# AIProduct

## Invalid API Key 错误提示原型

基于设计稿生成的 HTML + CSS 错误提示弹窗原型,用于展示 API 鉴权失败的场景。

### 文件

- `index.html` — 页面结构与少量交互(复制 Request ID、重新触发动画)
- `styles.css` — 深色主题样式、动画与响应式适配

### 设计要点

- 深色卡片(`#1c1c1f`)+ 细边框,柔和投影,贴合截图视觉
- 顶部:琥珀色警示图标 + 标题 `Invalid API key.`
- 中部:次级文案 `Unauthorized User API key`,中部下方分割线
- 底部:可点击的 `Copy Request (UUID)`,蓝色链接色 + 等宽字体显示请求 ID,带复制图标
- 交互:
  - 点击 "Copy Request" 可将请求 ID 写入剪贴板,并弹出底部 Snackbar 反馈
  - 点击 "重新显示提示" 可重放入场动画,便于走查
- 响应式:窄屏自动缩进、UUID 自动换行

### 预览

直接在浏览器中打开 `index.html` 即可查看,无需构建。

```bash
# 任选其一
python3 -m http.server 8080
# 或
npx serve .
```
