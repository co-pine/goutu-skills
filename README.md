# GouTu Skills (构图AI Agent Skills)

[![Website](https://img.shields.io/badge/Website-draw.lzkz.top-1971C2?style=flat-square)](https://draw.lzkz.top)
[![Online Editor](https://img.shields.io/badge/Online_Editor-GouTu_AI-2F9E44?style=flat-square)](https://draw.lzkz.top/draw)
[![npm](https://img.shields.io/npm/v/goutu-ai?style=flat-square&color=6741D9)](https://www.npmjs.com/package/goutu-ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

Official Agent Skills for generating hand-drawn **Excalidraw** technical diagrams (`.excalidraw` files & SVG previews) from natural language or codebases — covering 12 diagram types including system architecture, flowcharts, sequence diagrams, ER diagrams, network topology, data flows, state machines, mindmaps, org charts, timelines, comparisons, and quadrants.

Built by **[GouTu AI (构图AI)](https://draw.lzkz.top)** — compatible with Claude Code, Cursor, Codex, OpenClaw, Antigravity, Windsurf, and any AI agent supporting the open `SKILL.md` standard.

> **构图AI 官方 Agent Skills 技能包**：让 AI 编程助手在本地直接产出结构规范、手绘质感、无文字丢失的 `.excalidraw` 技术图表与 SVG 预览图（100% 离线免登录可用），并可无缝在 [构图AI 在线画布](https://draw.lzkz.top/draw) 中继续编辑与无水印导出。

---

## Quick Install (一键安装)

Install all 3 skills via the Vercel Skills CLI (`skills.sh`):

```bash
npx skills add co-pine/goutu-skills
```

Or install a single skill:

```bash
npx skills add co-pine/goutu-skills --skill goutu-excalidraw-diagram
```

---

## Included Skills

| Skill | Description | Trigger Examples |
| --- | --- | --- |
| **[`goutu-excalidraw-diagram`](skills/goutu-excalidraw-diagram/SKILL.md)** | Generate valid `.excalidraw` diagrams & SVG previews across all 12 diagram types with auto-repaired text bindings and anti-straight-line layout rules. | "Draw an Excalidraw diagram", "画一个手绘架构图", "生成 .excalidraw 文件" |
| **[`goutu-architecture-diagram`](skills/goutu-architecture-diagram/SKILL.md)** | Analyze a codebase or spec and draw layered system architecture, microservice topology, data-flow pipelines, or database ER diagrams. | "Draw the architecture of this repo", "画微服务架构图 / ER 图 / K8s 拓扑图" |
| **[`goutu-flowchart-sequence`](skills/goutu-flowchart-sequence/SKILL.md)** | Produce snake-layout flowcharts, lifeline sequence diagrams (sync/async arrows), and order/task state-machine diagrams. | "Draw a login sequence diagram", "画支付时序图 / 订单状态机 / 业务流程图" |

---

## Works Offline with the `goutu-ai` CLI & MCP Server

All skills pair seamlessly with the zero-dependency **[`goutu-ai`](https://www.npmjs.com/package/goutu-ai)** npm package ([source](https://github.com/co-pine/goutu)):

```bash
# List all 12 built-in diagram skills
npx -y goutu-ai skills

# Assemble Excalidraw system prompt + skill layout rules
npx -y goutu-ai prompt --skill architecture

# Build & auto-repair raw elements JSON into a valid .excalidraw file
npx -y goutu-ai build elements.json --fix -o architecture.excalidraw

# Validate bindings, geometry, arrow points, and layout density
npx -y goutu-ai validate architecture.excalidraw

# Render a lightweight standalone SVG preview
npx -y goutu-ai svg architecture.excalidraw -o architecture.svg
```

### Add as a Local Stdio MCP Server

```json
{
  "mcpServers": {
    "goutu-ai": {
      "command": "npx",
      "args": ["-y", "goutu-ai", "mcp"]
    }
  }
}
```

---

## Official Resources (相关链接)

- **Official Website (构图AI 官网)**: [https://draw.lzkz.top](https://draw.lzkz.top)
- **Online AI Excalidraw Editor (在线绘图)**: [https://draw.lzkz.top/draw](https://draw.lzkz.top/draw)
- **12 Diagram Skills (绘图技能库)**: [https://draw.lzkz.top/skills](https://draw.lzkz.top/skills)
- **Diagram Prompt Examples (行业示例库)**: [https://draw.lzkz.top/examples](https://draw.lzkz.top/examples)
- **Technical Diagramming Guides (绘图指南)**: [https://draw.lzkz.top/guides](https://draw.lzkz.top/guides)
- **Tool Comparisons (Mermaid / draw.io / Excalidraw 对比)**: [https://draw.lzkz.top/compare](https://draw.lzkz.top/compare)
- **CLI & MCP Package (`goutu-ai`)**: [https://github.com/co-pine/goutu](https://github.com/co-pine/goutu) · [https://www.npmjs.com/package/goutu-ai](https://www.npmjs.com/package/goutu-ai)
- **Open-Source Web Editor (`ai-excalidraw`)**: [https://github.com/co-pine/ai-excalidraw](https://github.com/co-pine/ai-excalidraw)

## License

MIT — see [LICENSE](LICENSE).
