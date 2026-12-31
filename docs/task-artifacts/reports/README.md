# 阶段报告

## 2026-12-31 · Vercel 依赖闭包

[924 个文件都在，为什么函数还会缺包？](26-1231-vercel-closure.html) 汇总了贡献站故障、复制对照和八仓后续计划。R22、R46、R52、R53 的原始记录见[实验台账](../experiments/README.md)。

下载 HTML 后用支持 DecompressionStream 的现代浏览器双击打开并启用 JavaScript。正文、图表、主题和导出均随文件提供，查看外部引用需要联网。GitHub 的文件预览只显示源码。

## 维护与恢复

[Archify 源稿](26-1231-vercel-closure.archify) 保留全部内容，Git 按仓库约定统一为 LF。HTML 解压后与原件逐字节一致。编辑时将副本命名为 `candidate.archify.md`，通过 Archify 生成单文件报告。用 gzip 压缩生成的 HTML 后将 Base64 文本替换到页面中 id 为 archive 的脚本块。归档版本无需构建。

在本目录运行以下 Node.js 命令可还原本次生成的未压缩 HTML，已存在的同名文件会受保护。

```sh
node -e "const fs=require('node:fs'),html=fs.readFileSync('26-1231-vercel-closure.html','utf8'),data=html.match(/<script id=\x22archive\x22[^>]*>([^<]+)</)[1];fs.writeFileSync('original.html',require('node:zlib').gunzipSync(Buffer.from(data,'base64')),{flag:'wx'})"
```

原件共 2,456,093 字节，SHA-256 为 `bce25c8627c3a2a1960322f2c30165a4571be48ba16a4f612818ea21937b6cbe`。
