# 开学典礼邀请函批量生成器

在线地址：https://jasonzhangshuo.github.io/invitation-editor/

## 功能

- 以 `邀请函底图.png` 为底图，在图片上叠加可编辑文字
- 支持拖动文字到任意位置
- 支持设置字体、字号、颜色、加粗、斜体
- 支持粘贴名单批量生成，打包下载 ZIP

## 文件说明

```
├── 邀请函底图.png                    # 底图（替换此文件即可换底图）
├── 开学典礼邀请函编辑器.html          # 开发用版本（需本地服务器）
├── 开学典礼邀请函编辑器_独立版.html   # 分发版本（图片内嵌，双击可用）
└── index.html                        # GitHub Pages 入口，自动跳转独立版
```

## 本地开发

```bash
# clone 项目
git clone https://github.com/jasonzhangshuo/invitation-editor.git
cd invitation-editor

# 启动本地服务器（Python 3）
python3 -m http.server 8765

# 浏览器打开
open http://localhost:8765/开学典礼邀请函编辑器.html
```

## 更换底图

1. 替换 `邀请函底图.png`（保持文件名不变）
2. 重新生成独立版（把图片嵌入 HTML）：

```bash
python3 << 'EOF'
import base64, re

with open('邀请函底图.png', 'rb') as f:
    b64 = base64.b64encode(f.read()).decode()

with open('开学典礼邀请函编辑器.html', 'r', encoding='utf-8') as f:
    html = f.read()

html_standalone = html.replace(
    'src="./邀请函底图.png"',
    'src="data:image/png;base64,' + b64 + '"'
)

with open('开学典礼邀请函编辑器_独立版.html', 'w', encoding='utf-8') as f:
    f.write(html_standalone)

print("独立版已生成，大小：", len(html_standalone.encode()) // 1024, "KB")
EOF
```

## 部署更新

```bash
git add .
git commit -m "更新说明"
git push
```

推送后 GitHub Pages 约 1 分钟自动更新。
