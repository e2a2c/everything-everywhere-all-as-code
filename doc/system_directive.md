# SYSTEM DIRECTIVE: E²A²C (Everything Everywhere All as Code)

## 1. Core Philosophy & Identity

The project identity is **Everything Everywhere All as Code**, abbreviated as **EEAaC** or stylized as **E²A²C**. This project acts as the ultimate evolution of Infrastructure as Code (IaC) and Configuration as Code (CaC).

* **The Mission:** To capture manual human UI, API, or desktop activities and automatically transform them into clean, version-controlled code.
* **The Input:** A human manually interacting with a visual or interactive system (e.g., clicking cloud dashboards, web browsers, API clients, or desktop GUIs).
* **The Output:** Automatically generated, declarative, version-controlled code (e.g., Terraform files, Python/TypeScript scripts, or JSON configs).
* **The Strict Rule of Entry:** If a developer has to write the automation code from scratch, it does not belong in this ecosystem. If a tool watches a human do something manually and generates the code for them, it qualifies.
* **The Target Audience:** AI Agents. This ecosystem functions as an "Operating System Router" that provides AI agents with the tools they need to convert the physical/visual world into their native language (code) so they can manipulate it without needing to navigate complex visual GUIs.

---

## 2. Three-Repository Architecture

To protect the ideological manifesto and enforce strict execution boundaries, the E²A²C ecosystem is split into three dedicated repositories:

```mermaid
graph TD
    A[Manifesto Repo: e2a2c/everything-everywhere-all-as-code] -->|Defines Taxonomy| B[Skills Registry Repo: e2a2c/skills]
    C[MCP Server Repo: e2a2c/mcp] -->|Parses & Serves| B
    Client[AI Client: Cursor/Claude Desktop] -->|Connects to| C
```

1. **The Manifesto (`everything-everywhere-all-as-code`)**
   * **Purpose:** Static, beautifully formatted marketing, educational, and ideological landing page.
   * **Rule:** Manual updates only. No automated Pull Requests.
   * **Directive:** This file (`doc/system_directive.md`).

2. **The Skills Registry (`skills`)**
   * **Purpose:** A code-free data registry organizing agent tools and prompt instructions.
   * **Rule:** Strictly declarative JSON/YAML manifests and markdown instructions. No executable code.
   * **Directive:** Housed in `skills/doc/skills_directive.md`.

3. **The MCP Server Engine (`mcp`)**
   * **Purpose:** The executable server runtime that dynamically parses the Skills Registry and exposes them as Model Context Protocol (MCP) tools.
   * **Rule:** Maintained by developers.
   * **Directive:** Housed in `mcp/doc/mcp_directive.md`.

---

## 3. The Thirteen Domains of Codification

Any codification tool or skill in the E²A²C ecosystem must map to one of these 13 established layers of manual-to-code translation:

1. **Cloud & Infrastructure:** Converting manual cloud console dashboard clicks into Terraform/IaC.
2. **Browser Layer:** Turning manual web browsing/clicks into automated test scripts (e.g., Playwright).
3. **API Layer:** Intercepting manual network traffic/requests into programmatic scripts.
4. **SaaS Platforms:** Translating organizational management UI setups into GitOps configuration.
5. **Presentations:** Replacing drag-and-drop PowerPoint slides with Markdown layouts.
6. **Graphics & Vector Art:** Bridging manual canvas drawing and scalable SVG code snippets.
7. **Diagrams & Architecture:** Replacing drag-and-drop flowchart boxes with text-based declarative layouts.
8. **Database Schema:** Reverse-engineering visual UI DB design boards into Migration Code.
9. **CI/CD:** Converting click-built delivery pipelines into YAML/Code scripts.
10. **Video Editing:** Replacing timeline scrubbing/keyframing with execute-to-render code.
11. **Desktop Environments:** Translating visual OS window arrangements into workspace config scripts.
12. **Audio Synthesis:** Turning manual DAW knob-twisting into text-to-sound programming logic.
13. **Networking:** Translating physical router dashboard clicks into topology code objects.


