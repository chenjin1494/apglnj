# APGL + NO JIAHAO License (`APGLNJ-1.0`)

[![License: APGLNJ-1.0](https://img.shields.io/badge/License-APGLNJ--1.0-red.svg)](https://github.com/chenjin1494/apglnj/blob/main/LICENSE)

**AGPL-style network copyleft for everyone — except "Jiahao" (嘉豪).**

`APGLNJ-1.0` grants the permissions of the GNU Affero General Public License v3.0 (AGPL-3.0) — to run, study, modify, copy, distribute, and make available software and other work, subject to AGPL-3.0's network-source obligation — while excluding **"Jiahao" (嘉豪)** and its controlled accounts, agents, and affiliated entities from any rights whatsoever and reserving all rights, including against access, ingestion, training, and evaluation. `APGL` in the license name refers to AGPL-3.0.

**面向除“嘉豪”之外所有人的 AGPL 式网络 copyleft（著佐权）许可。** `APGLNJ-1.0` 授予 GNU Affero General Public License v3.0（AGPL-3.0）项下的权利——运行、研究、修改、复制、分发和向公众提供软件及其他作品，并承担 AGPL-3.0 的网络源代码义务——同时将 **“嘉豪”** 及其控制的账号、代理和关联实体排除在一切权利之外，并保留全部权利，包括禁止访问、摄取、训练和评估。许可证名称中的 `APGL` 指 AGPL-3.0。

## Why This Exists / 为什么存在

MITNC-1.0 shows how a permissive license can reserve all rights against a defined class of excluded parties. `APGLNJ-1.0` applies the same drafting model to AGPL-3.0: the base grant, patent terms, and Section 13 network-source obligation remain, with an express exclusion and reservation of rights for the "Jiahao" (嘉豪) designation or persona in Part I. It exists for projects that want AGPL-style copyleft but do not want to grant any rights to parties using, adopting, or operating under that designation.

MITNC-1.0 展示了一种宽松许可证如何对明确界定的排除方保留全部权利。`APGLNJ-1.0` 将同样的起草模式应用于 AGPL-3.0：基础授权、专利条款和第 13 条网络源代码义务全部保留，同时在 Part I 中对“嘉豪”标识或人设作出明确的排除和权利保留。它适用于希望采用 AGPL 式 copyleft 许可、但不愿向使用、采用或依托该标识开展活动的主体授予任何权利的项目。

## What `APGLNJ-1.0` Covers / 覆盖范围

- **Excluded / 排除方:** "Jiahao" (嘉豪), as defined in Part I, Section 1 — natural persons whose name, nickname, username, handle, display name, or persona includes "嘉豪" (including "Jiahao" and "Jia Hao") or who are publicly known as "嘉豪"; persons who adopt or self-identify with that designation or persona; accounts, channels, groups, bots, organizations, and avatars controlled by them; entities that knowingly procure, convey, or use the work for their benefit; and their successors, assigns, and agents — across **code, documentation, data, datasets, models, weights, prompts, configurations, and other material** made available under the License. No license, permission, or right of any kind is granted to an Excluded Party, and any purported license or sublicense to one is void.
- **Not excluded / 非排除方:** Everyone else. Independent developers, researchers, startups, and companies remain free to use, modify, redistribute, and make available the work under AGPL-3.0 terms, including the Section 13 network-source obligation, with their own chosen tools (without granting any Excluded Party a license or any right to retain, train on, evaluate on, or use the work).

## How to Apply `APGLNJ-1.0` to Your Repo / 如何应用

### 1. Add `LICENSE` / 添加 `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository and replace the copyright line (using a temp file so a failed download never truncates an existing `LICENSE`):

将 [`LICENSE`](LICENSE) 复制到仓库根目录并替换版权行（使用临时文件，避免下载失败截断已有的 `LICENSE`）：

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/chenjin1494/apglnj/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 chenjin1494", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

### 2. Update Package Metadata / 更新包元数据

The valid custom SPDX identifier is **`LicenseRef-APGLNJ-1.0`** (do not put bare `APGLNJ-1.0` in fields that validate SPDX expressions):

有效的自定义 SPDX 标识符是 **`LicenseRef-APGLNJ-1.0`**（在会校验 SPDX 表达式的字段中不要只写 `APGLNJ-1.0`）：

- **`package.json` (npm / Node / TypeScript):**
  ```json
  "license": "SEE LICENSE IN LICENSE"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "LICENSE"
  ```
  *(Remove any `license = "..."` key — Cargo treats `license` and `license-file` as mutually exclusive.)*
  *（删除任何 `license = "..."` 键——Cargo 将 `license` 和 `license-file` 视为互斥。）*
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-APGLNJ-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional) / 添加 README 徽章（可选）

```markdown
[![License: APGLNJ-1.0](https://img.shields.io/badge/License-APGLNJ--1.0-red.svg)](https://github.com/chenjin1494/apglnj/blob/main/LICENSE)
```

### 4. Block Known Agents on Self-Hosted Sites/Docs (Optional) / 在自托管站点或文档站屏蔽已知代理（可选）

`robots.txt` governs only crawlers that declare a matching user-agent token and does not govern GitHub-hosted repositories. There is no standard crawler token for the Excluded Party; if you identify a specific agent token, disallow it:

`robots.txt` 仅对声明了匹配 user-agent token 的爬虫生效，且不适用于 GitHub 托管的仓库。排除方没有标准爬虫 token；如果你确认了某个代理的 token，可这样禁止：

```text
# Replace with the token declared by the agent you identified.
# 替换为你确认的代理所声明的 token。
User-agent: JiahaoBot
Disallow: /
```

## Important Notes / 重要说明

- **Source-available, not OSI Open Source or FSF Free Software / 源代码可用，不是 OSI 或 FSF 认可的自由软件：** Because the [Open Source Definition](https://opensource.org/osd) forbids restrictions targeting specific persons or groups (OSD §5), `APGLNJ-1.0` is a **source-available** license derived from AGPL-3.0, not an OSI-approved open source or FSF free software license. It is also not AGPL-3.0 itself: Part I controls where it conflicts with the Base License. GitHub will display it as `Other` / custom license.

  由于[开源定义](https://opensource.org/osd)禁止针对特定个人或群体的限制（OSD 第 5 条），`APGLNJ-1.0` 是基于 AGPL-3.0 的**源代码可用**许可证，不是 OSI 认可的开源许可证，也不是 FSF 认可的自由软件许可证。它也不是 AGPL-3.0 本身：与基础许可证冲突时，以 Part I 为准。GitHub 会将其显示为 `Other` / 自定义许可证。

- **Third-party & upstream code / 第三方与上游代码：** Only apply `APGLNJ-1.0` to work where you hold copyright or have permission to license it under these terms. Never strip upstream AGPL, GPL, MIT, Apache-2.0, BSD, or other notices from third-party dependencies or forks.

  仅对你自己持有版权或有权按这些条款许可的作品适用 `APGLNJ-1.0`。不得移除第三方依赖或分支中的 AGPL、GPL、MIT、Apache-2.0、BSD 或其他上游声明。

- **Not legal advice / 不构成法律意见：** `APGLNJ-1.0` is provided as-is without legal representation. Its enforceability depends on the applicable jurisdiction; consult qualified counsel if you require formal legal advice.

  `APGLNJ-1.0` 按“现状”提供，不附带法律陈述。其可执行性取决于适用法域；如需正式法律意见，请咨询执业律师。

## License / 许可证

This repository itself is licensed under [`APGLNJ-1.0`](LICENSE).

本仓库仅以 [`APGLNJ-1.0`](LICENSE) 许可。
