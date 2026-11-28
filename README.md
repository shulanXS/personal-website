# 车文杰的个人网站

这里收录我的 AI 应用项目、英文技术文章、小说、影视与游戏随笔，以及日常记录。[访问网站](https://www.chewenjie.com/)

## 网站栏目

| 栏目 | 内容 | 仓库位置 |
| --- | --- | --- |
| [技术文章](https://www.chewenjie.com/posts/) | 英文技术文章，正文可使用 MDX 组件 | [src/content/posts](src/content/posts/) |
| [个人创作](https://www.chewenjie.com/writing/) | 小说、随笔、观后感、角色分析和游戏测评 | [src/content/writing](src/content/writing/) |
| [碎碎念](https://www.chewenjie.com/notes/) | 日常短记和图片 | [src/content/notes](src/content/notes/) |
| [项目](https://www.chewenjie.com/projects/) | 项目简介与链接 | [src/data/projects.json](src/data/projects.json) |

## 本地开发

项目使用 Astro、TypeScript 和 Tailwind CSS，全文搜索由 Pagefind 提供。在仓库根目录运行以下命令。CI 使用 Node.js 24 和 pnpm 11.3.0。

```sh
pnpm install --frozen-lockfile
pnpm dev
```

打开终端显示的本地地址。要检查类型、生成静态页面和搜索索引，并预览构建结果，依次运行：

```sh
pnpm build
pnpm preview
```

## 发布内容

在 [Pages CMS](https://app.pagescms.org/) 中打开 `shulanXS/personal-website`，选择栏目并保存。CMS 会把修改提交到 GitHub。也可以直接在仓库中编辑。发布前以最新的 `main` 为基准，检查本次提交的文件清单；Cloudflare 完成生产部署后，可在正式网站核对页面。

- **个人创作**每篇一个 Markdown 文件。文件名使用 `<slug>.md`，文章地址为 `/writing/<slug>/`。选择对应的创作类型，例如随笔用 `essay`，游戏测评用 `game`。
- **技术文章**的 CMS 表单创建 `<slug>.mdx` 文件。标题、摘要和标签可单独编辑；修改 MDX 正文时请保留组件导入、JSX 和代码块。
- **碎碎念**以记录 ID 命名，可以只发图片。**项目**集中维护在同一个 JSON 文件中。
- 发布后的文章应保留原有 `slug`，以便旧链接继续可用。公开仓库中的草稿源文件也可在 GitHub 上查看。

表单字段见 [Pages CMS 配置](.pages.yml)，文章字段和校验规则见 [Astro 内容集合](src/content.config.ts)。

### 图片

上传到 CMS 媒体库的图片保存在 [public/uploads](public/uploads/)，正文使用 `/uploads/文件名` 引用。遇到 `413` 时，可先在本地压缩，再通过 CMS 上传：

```sh
npm run image:prepare -- ~/Pictures/photo.HEIC
```

若要直接将图片提交到 GitHub，先完成 `gh auth login`，再运行下方命令。脚本会输出图片路径，可复制到正文中。处理 HEIC 需要本机安装支持 HEVC 解码的 ffmpeg。批量发布时逐张上传，可避免多个提交同时更新分支引起冲突。

```sh
npm run image:upload -- ~/Pictures/photo.HEIC
```

## 主题与许可

网站基于 Sat Naing 的 [AstroPaper](https://github.com/satnaing/astro-paper) 开发。主题的 MIT 许可见 [LICENSE](LICENSE)。
