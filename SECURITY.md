# 安全政策（Security Policy）

本文档为 **TidaltoLabs** 组织的默认安全漏洞报告政策，适用于组织下所有未单独提供 `SECURITY.md` 的公开仓库与公开分发包（npm `@tidaltolabs/*`、PyPI `tidaltolabs-*` 及 GHCR 容器镜像）。

## 报告安全漏洞

如果您在 TidaltoLabs 的任何仓库、软件包或容器镜像中发现了安全漏洞，**请勿直接在公开 GitHub Issue 或 Pull Request 中披露细节**。

请通过电子邮件将漏洞信息私密发送至：

- **联系邮箱**：[contact@tidalto.com](mailto:contact@tidalto.com)

为便于快速定位与复现，请在邮件中尽量包含以下信息：

1. **受影响范围**：仓库名称、npm / PyPI 包名或容器镜像标签及具体版本号；
2. **问题描述**：漏洞类型、触发路径及潜在影响（例如权限绕过、XSS/SSRF、命令注入或路径穿越等）；
3. **复现材料**：最小复现步骤、PoC 或相关日志/截图；
4. **修复建议**（如有）。

## 响应与披露约定

- 我们会在收到报告后尽快确认收悉，并评估影响范围与严重程度；
- 在修复方案发布或提供缓解措施前，请配合保持信息私密，避免对下游用户造成影响；
- 完成修复并发布新版本后，我们将在对应的 Release Notes 或安全通告中予以说明。

---

## English Summary

If you discover a security vulnerability in any TidaltoLabs repository, npm/PyPI package, or container image without its own `SECURITY.md`, please report it privately via email to **[contact@tidalto.com](mailto:contact@tidalto.com)** instead of opening a public GitHub issue. Please include the affected package/version, impact summary, and minimal reproduction steps.
