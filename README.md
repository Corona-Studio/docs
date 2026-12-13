# docs [![Deploy](https://github.com/Corona-Studio/CSKB_Hosting/actions/workflows/deploy.yml/badge.svg)](https://github.com/Corona-Studio/CSKB_Hosting/actions/workflows/deploy.yml)

日冕知识库文档，使用纯 Markdown 与 JSON 元数据撰写，由 [Corona-Studio/CSKB_Hosting](https://github.com/Corona-Studio/CSKB_Hosting) 通过 Astro 静态构建为知识库站点。

## 简介

这里是日冕知识库官方仓库，里面包含了关于团队项目的详细介绍以及开发文档，同时也包含部分 Minecraft 游戏内容的相关规范。
目前已支持简体中文（`zhCN`）、繁体中文（`zhTW`）、英语（`enUS`）、俄语（`ruRU`）。项目使用 MIT 协议开源，欢迎广大热心网友帮助我们支持更多语言与完善内容！

<img width="1031" alt="CSKB" src="https://user-images.githubusercontent.com/25716486/218275312-68e63c3b-97d8-49d7-ae07-bc86f6e68fb0.png">

## 目录结构

```text
docs/
├── content/                # 各语言 Markdown 文档正文（纯 Markdown + YAML Frontmatter）
│   ├── zhCN/
│   ├── enUS/
│   ├── zhTW/
│   └── ruRU/
├── meta/                   # 与渲染框架无关的纯 JSON 站点元数据
│   ├── locales.json        # 语言包、首页 Hero / 特性卡片 / 界面文案
│   ├── navigation.json     # 顶部导航栏与左侧多级目录树
│   ├── team.json           # 团队成员信息
│   └── links.json          # 友情链接与赞助商信息
└── public/                 # 静态图片与字体资源（挂载至站点根路径 /）
```

## 帮助我们添加新语言或贡献内容

1. 点击右上方的 `Fork` 取得本仓库的可修改副本并克隆到本地。
2. [确定您即将翻译的语言的 i18n 缩写](https://segmentfault.com/a/1190000019287972)（例如 `zhTW`、`enUS`、`ruRU`）。
   **请注意：您需要平衡国际公认标准与当地语言习惯，任何会造成不良影响的内容均会被移除。**
3. 编辑 `meta/` 目录下的元数据：
   - 在 `meta/locales.json` 中添加对应语言的首页文案与 UI 翻译；
   - 在 `meta/navigation.json` 中参照 `zhCN` / `enUS` 结构添加顶部导航与侧边目录；
   - 如需补充本地化成员名称或岗位，可更新 `meta/team.json`。
4. 在 `content/` 目录下创建新的语言目录（例如 `content/jaJP/`），参照 `content/zhCN/` 编写或翻译对应的 Markdown 文档（建议保留相同的路径结构以支持跨语言页面直达切换）。
5. 建议在提交 PR 前通过 [CSKB_Hosting](https://github.com/Corona-Studio/CSKB_Hosting) 进行本地预览与完整性校验：
   - 将您的 `docs` 克隆到 `CSKB_Hosting/docs`；
   - 运行 `pnpm install && pnpm dev` 本地预览，或运行 `pnpm quality` 验证链接、图片与静态构建是否通过。

## 贡献

感谢每一位翻译作者与维护者的无私奉献！

### 多语言贡献者

<a href="https://github.com/Corona-Studio/docs/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Corona-Studio/docs" />
</a>
<br><br>

+ 中文
  - [老腊肉llr](https://github.com/laolarou726)
  - [法棍面包](https://github.com/fr1g)
  - [KormiMeiko](https://github.com/KormiMeiko) (繁体中文-台湾)
+ 英语
  - [Japerz](https://github.com/japerz12138) (en-US)
+ 俄语
  - [法棍面包](https://github.com/fr1g)
  - [Axillux](https://github.com/Axillux)

期待更多对我们的工作感兴趣的热心市民加入到翻译之中！

### 内容维护者

- [老腊肉llr](https://github.com/laolarou726)
- [法棍面包](https://github.com/fr1g)
- [Japerz](https://github.com/japerz12138)
- [zzh](https://github.com/Cherter821)
- [Xysgh](https://github.com/xysgh)
- [Fovlin](https://github.com/fovlin)

<br><br>

![Alt](https://repobeats.axiom.co/api/embed/243ea556dfcaf8738e432d5347cbcf91855f6ddd.svg "Repobeats analytics image")
