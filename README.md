# TidaltoLabs/.github

[TidaltoLabs](https://github.com/TidaltoLabs) 组织公开主页与组织级共享配置仓库。

## 目录结构

| 路径 | 用途 |
| --- | --- |
| [`profile/README.md`](profile/README.md) | TidaltoLabs GitHub 组织公开主页（展示生态全景、全部公开仓库、PyPI / npm 分发包与权威文档导航） |
| [`profile/assets/`](profile/assets/) | 组织主页引用的品牌横向 SVG（源自潮汐之上品牌套件，图形 A · Labs 浅色/深色主题） |
| [`avatar/`](avatar/) | 组织头像素材（512px 浅色/深色 PNG） |
| [`SECURITY.md`](SECURITY.md) | 组织级默认安全政策（供组织下未单独声明 `SECURITY.md` 的公开仓库继承使用） |

## 维护约定

1. **仅收录公开项目仓库**：私有仓库不得写入 `profile/README.md` 或任何公开索引文件。
2. **不硬编码静态版本号**：组织主页仅维护仓库链接、分发包链接（PyPI / npm / GHCR）及生态文档入口；具体版本号由各包注册表及 `agent-kit` / `markdown-kit` 的 `COMPATIBILITY.md` 承担单一事实来源。
3. **新增或调整同步**：当组织内新增公开仓库、拆分公共包或新增重点文档入口时，同步更新 `profile/README.md` 对应分区与文档导航。
