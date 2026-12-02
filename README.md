# 齐藤 PV 作品集 · 静态发布仓库

这个仓库只放静态网站文件，供 Cloudflare Pages 自动部署。

## 首次部署

1. 用 GitHub Desktop 添加本地仓库：选择这个 `saito-pv-portfolio` 文件夹
2. Publish repository（建议 Public 或 Private 均可）
3. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git
4. 选择该仓库
   - Framework preset：None
   - Build command：留空（或 `echo "no build"`）
   - Build output directory：`/`（如果界面不接受，填 `.`）
5. 部署后得到免费的 `https://项目名.pages.dev`

## 关于作品封面

所有作品封面都保存在 B 站 CDN，`data.json` 里记录的是远程图片地址，所以这个仓库里没有每位作品的 jpg 文件是正常的。`covers/` 里的旧示例图已经移除，避免和真实作品混淆。

## 以后只更新作品数据

1. 本地启动后台，修改作品并保存
2. 在项目根目录运行：

```bash
npm run static:data
```

如果这个仓库已经移动到外接硬盘，用 `STATIC_DIR` 指向新位置：

```bash
STATIC_DIR="/Volumes/T7 Shield 1/saito-pv-portfolio" npm run static:data
```

3. GitHub Desktop 里只会看到 `data.json` 变化
4. Commit → Push
5. Cloudflare Pages 自动重新部署，刷新线上页面即可看到

## 把仓库移动到外接硬盘

可以。这个文件夹是自包含的，整个文件夹（包括隐藏的 `.git`）一起移动即可。

1. 移动前先关闭 GitHub Desktop，确保没有未提交的修改
2. 把整个 `saito-pv-portfolio` 文件夹移动到外接硬盘
3. 重新打开 GitHub Desktop → Add Local Repository → 选择新位置
4. 远程 GitHub 仓库和 Cloudflare Pages 都不受影响

移动后运行更新命令时，要指定新路径：

```bash
STATIC_DIR="/Volumes/T7 Shield 1/saito-pv-portfolio" npm run static:data
```

如果外接硬盘没有挂载，命令会直接报错，避免把旧数据提交上去。

> 建议外接硬盘使用 APFS 格式；exFAT 也能用，但 Git 在 exFAT 上会稍慢。  
> 拔盘前先关闭 GitHub Desktop，避免 Git 索引损坏。

## 改代码 / 改样式时

在项目根目录运行：

```bash
npm run build
```

然后把 `dist` 里面的内容重新复制到本仓库根目录，保留 `_headers`、`.nojekyll` 和这个 README，再 Commit → Push。

## 不要上传

- `data/db.json`（后台原始数据，包含真实客户字段）
- `.env`（后台密码）
- `pv-portfolio-tencent` 完整服务器包

这个仓库只包含公开安全的 `data.json`。
