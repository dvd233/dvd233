<h1 align="center">
  <a name="dvd--ai-full-stack-engineer"></a>
  <picture>
    <source media="(max-width: 900px)" srcset="assets/spectral-intro-compact.svg">
    <img src="assets/spectral-intro.svg" width="100%" alt="Hello, I’m dvd · AI Full-Stack Engineer">
  </picture>
</h1>

<p>
  <a href="https://cdn.jsdelivr.net/gh/dvd233/dvd233@23d05a9d5212d37684a810c4c28137d881070098/assets/demo-sanitized-1080p60-muted.mp4">
    <picture>
      <source media="(max-width: 767px)" srcset="assets/spectral-film-mobile.webp">
      <img src="assets/spectral-film.webp" width="100%" alt="Play the hyperspectral reconstruction demo. A camera frame, 30 reconstructed bands and a plot of the selected pixel’s spectrum.">
    </picture>
  </a>
</p>

<a name="hyperspectral-reconstruction-demo"></a>
[Play the hyperspectral demo · 10.75 s, silent](https://cdn.jsdelivr.net/gh/dvd233/dvd233@23d05a9d5212d37684a810c4c28137d881070098/assets/demo-sanitized-1080p60-muted.mp4) · [Still frame](https://github.com/dvd233/dvd233/blob/cb92e3eb0c7bacf655d355e856b35d2cde9550f4/assets/demo-poster-1920x1080.png) · [Engineering work](#selected-engineering-work)

The desktop app reconstructs 30 spectral bands from a camera frame. Selecting a pixel plots its spectrum across those bands.

I was responsible for the lightweight reconstruction model and dataset. I also built the desktop modules for camera capture, the interface, spectral plots and saving results. The demo shows an earlier private prototype. Its code and data remain private.

<details open>
<summary>Animation and download</summary>

[GitHub animation · 23.4 MiB](https://github.com/dvd233/dvd233/blob/23d05a9d5212d37684a810c4c28137d881070098/assets/demo-loop.webp) · [Download MP4 · 3.45 MiB](https://github.com/dvd233/dvd233/raw/23d05a9d5212d37684a810c4c28137d881070098/assets/demo-sanitized-1080p60-muted.mp4) (1080p, 60 fps)

</details>

## Selected engineering work

<p align="center">
  <a href="https://github.com/QwenLM/qwen-code/pull/11300"><img src="assets/case-qwen.svg#motion" width="272" alt="Qwen Code keeps hook-created commits on rollback. Delete the newly created branch only if its tip still matches the starting commit. Merged PR 11300."></a>
  <a href="https://github.com/Tencent/WeKnora/pull/3228"><img src="assets/case-weknora.svg#motion" width="272" alt="WeKnora keeps all four PDF quantities (124, 237, 68 and 91). Layout distinguishes these values from page numbers and chart labels. Merged PR 3228."></a>
  <a href="https://github.com/volcengine/OpenViking/pull/5318"><img src="assets/case-openviking.svg#motion" width="272" alt="OpenViking writes new memory injections with the producer-owned plugin:openviking-memory source kind. Replay still recognizes the legacy OpenViking plugin tag. Merged AI-generated PR 5318."></a>
</p>

- **[Qwen Code · Git rollback](https://github.com/QwenLM/qwen-code/pull/11300)** — A checkout hook can make a commit and then fail. Rollback now keeps the new branch if its tip moved, so the commit stays reachable.
- **[WeKnora · PDF extraction](https://github.com/Tencent/WeKnora/pull/3228)** — The PDF parser kept a quantity heading but discarded all four values beneath it. It now keeps those rows and uses the surrounding layout to identify page numbers and chart labels.
- **[OpenViking · Agent memory](https://github.com/volcengine/OpenViking/pull/5318)** — DeepSeek Harness rejected the old memory tag before it could save a turn. The plugin now writes its own source tag and still recognizes the legacy tag when replaying older sessions. This merged PR was AI-generated.

[Explore merged contributions across 26 selected projects](#user-content-selected-projects)

## Tech stack

**[Ant Design X · Request lifecycle](https://github.com/ant-design/x/pull/2066)** — An HTTP 200 response can still report a business error. The SDK now ends the failed request while keeping the loading state of any newer request intact.

<details open>
<summary>React and TypeScript · Python and PyTorch · Node.js and PostgreSQL · Rust and Tauri</summary>

<p align="center">
  <picture><source media="(max-width: 650px)" srcset="assets/tech-stack-compact.svg"><img class="tech-stack" src="assets/tech-stack.svg" width="100%" alt="Tech stack: React, TypeScript, Vite, and React Flow for interfaces; Python, PyTorch, LangGraph, and MCP for AI applications; Node.js, NestJS, PostgreSQL, and Redis for backend and data; Rust, Tauri, Git, SSE, and WebSocket for client delivery. Also shown: HTML5, CSS3, JavaScript, Zustand, Webpack, Rspack, LangChain, pgvector, RBAC, diff and rollback, and the 400–700 nm imaging range."></picture>
</p>

</details>

<details open>
<summary>AI development tools (8)</summary>

<p align="center">
  <a href="https://github.com/MoonshotAI/kimi-cli" title="Kimi Code"><picture><source media="(max-width: 360px)" srcset="assets/tool-kimi.svg" width="113" height="44"><img src="assets/tool-kimi.svg" alt="Kimi Code"></picture></a>
  <a href="https://github.com/openai/codex" title="Codex"><picture><source media="(max-width: 360px)" srcset="assets/tool-codex.svg" width="113" height="44"><img src="assets/tool-codex.svg" alt="Codex"></picture></a>
  <a href="https://pi.dev/" title="Pi"><picture><source media="(max-width: 360px)" srcset="assets/tool-pi.svg" width="113" height="44"><img src="assets/tool-pi.svg" alt="Pi"></picture></a>
  <a href="https://github.com/anthropics/claude-code" title="Claude Code"><picture><source media="(max-width: 360px)" srcset="assets/tool-claude.svg" width="113" height="44"><img src="assets/tool-claude.svg" alt="Claude Code"></picture></a><br>
  <a href="https://github.com/NousResearch/hermes-agent" title="Hermes"><picture><source media="(max-width: 360px)" srcset="assets/tool-hermes.svg" width="113" height="44"><img src="assets/tool-hermes.svg" alt="Hermes"></picture></a>
  <a href="https://github.com/anomalyco/opencode" title="OpenCode"><picture><source media="(max-width: 360px)" srcset="assets/tool-opencode.svg" width="113" height="44"><img src="assets/tool-opencode.svg" alt="OpenCode"></picture></a>
  <a href="https://github.com/zai-org/zcode-plugins" title="ZCode"><picture><source media="(max-width: 360px)" srcset="assets/tool-zcode.svg" width="113" height="44"><img src="assets/tool-zcode.svg" alt="ZCode"></picture></a>
  <a href="https://github.com/deepseek-ai/deepseek-harness" title="DeepSeek Harness"><picture><source media="(max-width: 360px)" srcset="assets/tool-deepseek-harness.svg" width="113" height="44"><img src="assets/tool-deepseek-harness.svg" alt="DeepSeek Harness"></picture></a>
</p>

</details>

## 🌐 Open-source contributions

I contribute fixes and features focused on agent interoperability, reliable developer tools, and frontend interactions.

### <a id="selected-projects"></a>🏆 Merged contributions

<sub>⭐ opens the upstream repository, where GitHub displays its current star count.</sub>

<p>💬 <a href="https://github.com/QwenLM/qwen-code" title="QwenLM/qwen-code"><img src="assets/project/qwenlm--qwen-code.svg" width="173" height="26" align="absmiddle" alt="QwenLM/qwen-code"></a> &nbsp;<a href="https://github.com/QwenLM/qwen-code" title="Upstream stars for QwenLM/qwen-code"><kbd>⭐ <!--stars:QwenLM/qwen-code-->31.3k<!--/stars--></kbd></a><br>
Kept hook-created commits reachable after a failed checkout <a href="https://github.com/QwenLM/qwen-code/pull/11300" title="QwenLM/qwen-code#11300"><kbd>#11300</kbd></a>.</p>

<details>
<summary>Rollback test · 7 more PRs</summary>

<p>When a checkout hook commits and then fails, its commit stays reachable on the new branch. If the hook fails without moving the branch tip, rollback deletes the new branch.</p>

<ul>
  <li>Preserved discovered MCP registration URLs <a href="https://github.com/QwenLM/qwen-code/pull/12205" title="QwenLM/qwen-code#12205"><kbd>#12205</kbd></a> and kept tools available when a server lacked an optional method <a href="https://github.com/QwenLM/qwen-code/pull/12500" title="QwenLM/qwen-code#12500"><kbd>#12500</kbd></a>.</li>
  <li>Disabled LSP for the ACP configuration used in MCP discovery <a href="https://github.com/QwenLM/qwen-code/pull/12256" title="QwenLM/qwen-code#12256"><kbd>#12256</kbd></a>, isolated npm packaging diagnostics from verifier output <a href="https://github.com/QwenLM/qwen-code/pull/12367" title="QwenLM/qwen-code#12367"><kbd>#12367</kbd></a>, and documented ACP writer recovery after an ungraceful shutdown <a href="https://github.com/QwenLM/qwen-code/pull/12268" title="QwenLM/qwen-code#12268"><kbd>#12268</kbd></a>.</li>
  <li>Recognized read-only <code>sed</code> aliases <a href="https://github.com/QwenLM/qwen-code/pull/12221" title="QwenLM/qwen-code#12221"><kbd>#12221</kbd></a> and tested deferred MCP tool calls in the SDK end to end <a href="https://github.com/QwenLM/qwen-code/pull/12365" title="QwenLM/qwen-code#12365"><kbd>#12365</kbd></a>.</li>
</ul>

</details>

<p>📖 <a href="https://github.com/Tencent/WeKnora" title="Tencent/WeKnora"><img src="assets/project/tencent--weknora.svg" width="150" height="26" align="absmiddle" alt="Tencent/WeKnora"></a> &nbsp;<a href="https://github.com/Tencent/WeKnora" title="Upstream stars for Tencent/WeKnora"><kbd>⭐ <!--stars:Tencent/WeKnora-->39.4k<!--/stars--></kbd></a><br>
Fixed PDF text extraction that dropped all four values in a quantity column <a href="https://github.com/Tencent/WeKnora/pull/3228" title="Tencent/WeKnora#3228"><kbd>#3228</kbd></a>.</p>

<details>
<summary>PDF cleanup test · 5 more PRs</summary>

<p>The old parser dropped four standalone values under <code>Quantity</code>. The regression test checks that the extracted text retains all four (124, 237, 68 and 91).</p>

<ul>
  <li>Exposed structured wiki output in MCP results <a href="https://github.com/Tencent/WeKnora/pull/3590" title="Tencent/WeKnora#3590"><kbd>#3590</kbd></a>.</li>
  <li>Reported host-project lookup failures <a href="https://github.com/Tencent/WeKnora/pull/3611" title="Tencent/WeKnora#3611"><kbd>#3611</kbd></a> and interrupted pagination reads <a href="https://github.com/Tencent/WeKnora/pull/3983" title="Tencent/WeKnora#3983"><kbd>#3983</kbd></a>, and restored paginated results in CLI text mode <a href="https://github.com/Tencent/WeKnora/pull/3984" title="Tencent/WeKnora#3984"><kbd>#3984</kbd></a>.</li>
  <li>Kept the caret in place when outdenting Markdown lists <a href="https://github.com/Tencent/WeKnora/pull/4071" title="Tencent/WeKnora#4071"><kbd>#4071</kbd></a>.</li>
</ul>

</details>

<p>🧠 <a href="https://github.com/volcengine/OpenViking" title="volcengine/OpenViking"><img src="assets/project/volcengine--openviking.svg" width="189" height="26" align="absmiddle" alt="volcengine/OpenViking"></a> &nbsp;<a href="https://github.com/volcengine/OpenViking" title="Upstream stars for volcengine/OpenViking"><kbd>⭐ <!--stars:volcengine/OpenViking-->43.6k<!--/stars--></kbd></a><br>
An AI-generated fix restored DeepSeek Harness memory injection with legacy replay support <a href="https://github.com/volcengine/OpenViking/pull/5318" title="volcengine/OpenViking#5318"><kbd>#5318</kbd></a>.</p>

<details>
<summary>2 more AI-generated PRs</summary>

<ul>
  <li>Kept broad MCP recall queries from being narrowed to the process workspace <a href="https://github.com/volcengine/OpenViking/pull/5346" title="volcengine/OpenViking#5346"><kbd>#5346</kbd></a>.</li>
  <li>Excluded captured message parts from OpenCode plugin state snapshots <a href="https://github.com/volcengine/OpenViking/pull/5179" title="volcengine/OpenViking#5179"><kbd>#5179</kbd></a>.</li>
</ul>

</details>

<p>🔍 <a href="https://github.com/alibaba/open-code-review" title="alibaba/open-code-review"><img src="assets/project/alibaba--open-code-review.svg" width="213" height="26" align="absmiddle" alt="alibaba/open-code-review"></a> &nbsp;<a href="https://github.com/alibaba/open-code-review" title="Upstream stars for alibaba/open-code-review"><kbd>⭐ <!--stars:alibaba/open-code-review-->59.3k<!--/stars--></kbd></a><br>
Kept interrupted writes from truncating existing reports <a href="https://github.com/alibaba/open-code-review/pull/1160" title="alibaba/open-code-review#1160"><kbd>#1160</kbd></a>.</p>

<details>
<summary>4 more PRs · configuration, templates and viewer</summary>

<ul>
  <li>Preserved unknown provider and MCP fields during configuration updates <a href="https://github.com/alibaba/open-code-review/pull/1508" title="alibaba/open-code-review#1508"><kbd>#1508</kbd></a>.</li>
  <li>Added Pug <a href="https://github.com/alibaba/open-code-review/pull/1114" title="alibaba/open-code-review#1114"><kbd>#1114</kbd></a> and Jinja <a href="https://github.com/alibaba/open-code-review/pull/1056" title="alibaba/open-code-review#1056"><kbd>#1056</kbd></a> template support.</li>
  <li>Wrapped long session metadata on mobile <a href="https://github.com/alibaba/open-code-review/pull/1458" title="alibaba/open-code-review#1458"><kbd>#1458</kbd></a>.</li>
</ul>

</details>

<p>🛠️ <a href="https://github.com/Tencent/teamai-cli" title="Tencent/teamai-cli"><img src="assets/project/tencent--teamai-cli.svg" width="155" height="26" align="absmiddle" alt="Tencent/teamai-cli"></a> &nbsp;<a href="https://github.com/Tencent/teamai-cli" title="Upstream stars for Tencent/teamai-cli"><kbd>⭐ <!--stars:Tencent/teamai-cli-->6.1k<!--/stars--></kbd></a><br>
Protected local edits when pushing to an explicit team branch <a href="https://github.com/Tencent/teamai-cli/pull/690" title="Tencent/teamai-cli#690"><kbd>#690</kbd></a>.</p>

<details>
<summary>8 more PRs · sync and agent hooks</summary>

<ul>
  <li>Kept configuration changes on the branch selected for a push <a href="https://github.com/Tencent/teamai-cli/pull/820" title="Tencent/teamai-cli#820"><kbd>#820</kbd></a>.</li>
  <li>Added opt-in DeepSeek Harness hooks with uninstall cleanup <a href="https://github.com/Tencent/teamai-cli/pull/689" title="Tencent/teamai-cli#689"><kbd>#689</kbd></a>.</li>
  <li>Mirrored deleted files during a push <a href="https://github.com/Tencent/teamai-cli/pull/651" title="Tencent/teamai-cli#651"><kbd>#651</kbd></a> and preserved namespaced rule destinations <a href="https://github.com/Tencent/teamai-cli/pull/654" title="Tencent/teamai-cli#654"><kbd>#654</kbd></a>.</li>
  <li>Pulled shared root instructions <a href="https://github.com/Tencent/teamai-cli/pull/653" title="Tencent/teamai-cli#653"><kbd>#653</kbd></a> and anchored project-relative documentation paths <a href="https://github.com/Tencent/teamai-cli/pull/652" title="Tencent/teamai-cli#652"><kbd>#652</kbd></a>.</li>
  <li>Cleaned up OpenCode hook listeners <a href="https://github.com/Tencent/teamai-cli/pull/688" title="Tencent/teamai-cli#688"><kbd>#688</kbd></a> and preserved additional roles selected during initialization <a href="https://github.com/Tencent/teamai-cli/pull/765" title="Tencent/teamai-cli#765"><kbd>#765</kbd></a>.</li>
</ul>

</details>

<p>🤖 <a href="https://github.com/agentscope-ai/agentscope" title="agentscope-ai/agentscope"><img src="assets/project/agentscope-ai--agentscope.svg" width="207" height="26" align="absmiddle" alt="agentscope-ai/agentscope"></a> &nbsp;<a href="https://github.com/agentscope-ai/agentscope" title="Upstream stars for agentscope-ai/agentscope"><kbd>⭐ <!--stars:agentscope-ai/agentscope-->37.4k<!--/stars--></kbd></a><br>
Preserved tool data-block IDs when replay merged streamed Base64 chunks <a href="https://github.com/agentscope-ai/agentscope/pull/2551" title="agentscope-ai/agentscope#2551"><kbd>#2551</kbd></a>.</p>

<details>
<summary>1 more PR · Windows example server</summary>

<ul>
  <li>Restored subprocess execution in the Windows example server by disabling hot reload <a href="https://github.com/agentscope-ai/agentscope/pull/2434" title="agentscope-ai/agentscope#2434"><kbd>#2434</kbd></a>.</li>
</ul>

</details>

<p>🤖 <a href="https://github.com/ant-design/x/pull/2066" title="ant-design/x#2066"><img src="assets/project/ant-design--x.svg" width="150" height="26" align="absmiddle" alt="ant-design/x#2066"></a> &nbsp;<a href="https://github.com/ant-design/x" title="Upstream stars for ant-design/x"><kbd>⭐ <!--stars:ant-design/x-->4.9k<!--/stars--></kbd></a><br>
Fixed <code>XRequest</code> loading state after JSON business errors, without letting stale failures finish newer requests.</p>

<p>📱 <a href="https://github.com/NervJS/taro" title="NervJS/taro"><img src="assets/project/nervjs--taro.svg" width="107" height="26" align="absmiddle" alt="NervJS/taro"></a> &nbsp;<a href="https://github.com/NervJS/taro" title="Upstream stars for NervJS/taro"><kbd>⭐ <!--stars:NervJS/taro-->37.8k<!--/stars--></kbd></a><br>
Emitted a stylesheet for every mini-program page sharing a CSS asset <a href="https://github.com/NervJS/taro/pull/19492" title="NervJS/taro#19492"><kbd>#19492</kbd></a>.</p>

<details>
<summary>7 more PRs · components, mini-programs and React Native</summary>

<ul>
  <li>Centered <code>aspectFit</code> images horizontally <a href="https://github.com/NervJS/taro/pull/19491" title="NervJS/taro#19491"><kbd>#19491</kbd></a>.</li>
  <li>Supported the phone-number quota toast on WeChat <a href="https://github.com/NervJS/taro/pull/19493" title="NervJS/taro#19493"><kbd>#19493</kbd></a> and the hold-keyboard input prop on Swan <a href="https://github.com/NervJS/taro/pull/19494" title="NervJS/taro#19494"><kbd>#19494</kbd></a>.</li>
  <li>Fixed request declarations <a href="https://github.com/NervJS/taro/pull/19495" title="NervJS/taro#19495"><kbd>#19495</kbd></a> and added <code>requestCommonPayment</code> typings <a href="https://github.com/NervJS/taro/pull/19496" title="NervJS/taro#19496"><kbd>#19496</kbd></a>.</li>
  <li>Preserved real upload filenames in React Native <a href="https://github.com/NervJS/taro/pull/19507" title="NervJS/taro#19507"><kbd>#19507</kbd></a> and installed the missing Babel preset <a href="https://github.com/NervJS/taro/pull/19521" title="NervJS/taro#19521"><kbd>#19521</kbd></a>.</li>
</ul>

</details>

<p>🧪 <a href="https://github.com/PKU-YuanGroup/OpenAI4S/pull/216" title="PKU-YuanGroup/OpenAI4S#216"><img src="assets/project/pku-yuangroup--openai4s.svg" width="240" height="26" align="absmiddle" alt="PKU-YuanGroup/OpenAI4S#216"></a> &nbsp;<a href="https://github.com/PKU-YuanGroup/OpenAI4S" title="Upstream stars for PKU-YuanGroup/OpenAI4S"><kbd>⭐ <!--stars:PKU-YuanGroup/OpenAI4S-->680<!--/stars--></kbd></a><br>
Prevented stale execution-history responses from replacing newer cells through per-frame request ownership, with unit and browser regression coverage.</p>

<p>📊 <a href="https://github.com/grafana/grafana-pathfinder-app" title="grafana/grafana-pathfinder-app"><img src="assets/project/grafana--grafana-pathfinder-app.svg" width="254" height="26" align="absmiddle" alt="grafana/grafana-pathfinder-app"></a> &nbsp;<a href="https://github.com/grafana/grafana-pathfinder-app" title="Upstream stars for grafana/grafana-pathfinder-app"><kbd>⭐ <!--stars:grafana/grafana-pathfinder-app-->24<!--/stars--></kbd></a><br>
Made bulk deletion of root and nested blocks undoable in one step <a href="https://github.com/grafana/grafana-pathfinder-app/pull/1890" title="grafana/grafana-pathfinder-app#1890"><kbd>#1890</kbd></a>.</p>

<details>
<summary>Project notes · 31 merged PRs</summary>

<ul>
  <li>A single selection can include root blocks, section children and conditional-branch blocks. The editor asks for confirmation before applying that selection as one edit.</li>
  <li>Across 31 merged PRs, the work also covered the coda VM lifecycle, documentation retrieval, lint and end-to-end coverage.</li>
</ul>

</details>

<p>🧱 <a href="https://github.com/mui/material-ui/pull/49318" title="mui/material-ui#49318"><img src="assets/project/mui--material-ui.svg" width="185" height="26" align="absmiddle" alt="mui/material-ui#49318"></a> &nbsp;<a href="https://github.com/mui/material-ui" title="Upstream stars for mui/material-ui"><kbd>⭐ <!--stars:mui/material-ui-->99.5k<!--/stars--></kbd></a><br>
Fixed inline completion for automatically highlighted Autocomplete options, while preserving typed input, text selection, and freeSolo behavior.</p>

<p>🔗 <a href="https://github.com/CopilotKit/CopilotKit/pull/7761" title="CopilotKit/CopilotKit#7761"><img src="assets/project/copilotkit--copilotkit.svg" width="209" height="26" align="absmiddle" alt="CopilotKit/CopilotKit#7761"></a> &nbsp;<a href="https://github.com/CopilotKit/CopilotKit" title="Upstream stars for CopilotKit/CopilotKit"><kbd>⭐ <!--stars:CopilotKit/CopilotKit-->39.2k<!--/stars--></kbd></a><br>
Added CI coverage for native Strands tool lifecycles in a separate test process, checking state and history restoration, generated IDs, and session isolation.</p>

<p>🔬 <a href="https://github.com/web-infra-dev/rsdoctor" title="web-infra-dev/rsdoctor"><img src="assets/project/web-infra-dev--rsdoctor.svg" width="183" height="26" align="absmiddle" alt="web-infra-dev/rsdoctor"></a> &nbsp;<a href="https://github.com/web-infra-dev/rsdoctor" title="Upstream stars for web-infra-dev/rsdoctor"><kbd>⭐ <!--stars:web-infra-dev/rsdoctor-->1.2k<!--/stars--></kbd></a><br>
Restored Windows module-size measurements that incorrectly stayed at zero <a href="https://github.com/web-infra-dev/rsdoctor/pull/2102" title="web-infra-dev/rsdoctor#2102"><kbd>#2102</kbd></a>.</p>

<details>
<summary>2 more PRs · bundle analysis</summary>

<ul>
  <li>Applied the selected units to bundle-size filters <a href="https://github.com/web-infra-dev/rsdoctor/pull/2075" title="web-infra-dev/rsdoctor#2075"><kbd>#2075</kbd></a>.</li>
  <li>Made module trees sortable by bundled size or source size <a href="https://github.com/web-infra-dev/rsdoctor/pull/2101" title="web-infra-dev/rsdoctor#2101"><kbd>#2101</kbd></a>.</li>
</ul>

</details>

<p>⚛️ <a href="https://github.com/alibaba/hooks" title="alibaba/hooks"><img src="assets/project/alibaba--hooks.svg" width="124" height="26" align="absmiddle" alt="alibaba/hooks"></a> &nbsp;<a href="https://github.com/alibaba/hooks" title="Upstream stars for alibaba/hooks"><kbd>⭐ <!--stars:alibaba/hooks-->15.0k<!--/stars--></kbd></a><br>
Reset <code>loadingMore</code> after cancellation so infinite scrolling can resume <a href="https://github.com/alibaba/hooks/pull/2970" title="alibaba/hooks#2970"><kbd>#2970</kbd></a>.</p>

<details>
<summary>2 more PRs · types and storage</summary>

<ul>
  <li>Preserved non-nullable ref return types and covered them with declaration-emission regression tests <a href="https://github.com/alibaba/hooks/pull/2956" title="alibaba/hooks#2956"><kbd>#2956</kbd></a>.</li>
  <li>Clarified the synchronization scope of session storage <a href="https://github.com/alibaba/hooks/pull/2972" title="alibaba/hooks#2972"><kbd>#2972</kbd></a>.</li>
</ul>

</details>

<p>🛠️ <a href="https://github.com/ant-design/ant-design-cli/pull/241" title="ant-design/ant-design-cli#241"><img src="assets/project/ant-design--ant-design-cli.svg" width="233" height="26" align="absmiddle" alt="ant-design/ant-design-cli#241"></a> &nbsp;<a href="https://github.com/ant-design/ant-design-cli" title="Upstream stars for ant-design/ant-design-cli"><kbd>⭐ <!--stars:ant-design/ant-design-cli-->266<!--/stars--></kbd></a><br>
Enabled JSX-in-<code>.js</code> analysis in <code>antd usage</code> and <code>antd lint</code>, while preserving genuine syntax-error reporting.</p>

<p>🧩 <a href="https://github.com/Tencent/tdesign-vue-next" title="Tencent/tdesign-vue-next"><img src="assets/project/tencent--tdesign-vue-next.svg" width="208" height="26" align="absmiddle" alt="Tencent/tdesign-vue-next"></a> &nbsp;<a href="https://github.com/Tencent/tdesign-vue-next" title="Upstream stars for Tencent/tdesign-vue-next"><kbd>⭐ <!--stars:Tencent/tdesign-vue-next-->2.2k<!--/stars--></kbd></a><br>
Kept TreeSelect values in sync when users removed tags in all-value mode <a href="https://github.com/Tencent/tdesign-vue-next/pull/6998" title="Tencent/tdesign-vue-next#6998"><kbd>#6998</kbd></a>.</p>

<details>
<summary>3 more PRs · component behavior</summary>

<ul>
  <li>Restored the Dropdown <code>onClick</code> option type <a href="https://github.com/Tencent/tdesign-vue-next/pull/6959" title="Tencent/tdesign-vue-next#6959"><kbd>#6959</kbd></a>.</li>
  <li>Handled functional submenu parents in Menu <a href="https://github.com/Tencent/tdesign-vue-next/pull/6967" title="Tencent/tdesign-vue-next#6967"><kbd>#6967</kbd></a>.</li>
  <li>Restored retained InputNumber values after clearing and blurring the input <a href="https://github.com/Tencent/tdesign-vue-next/pull/6995" title="Tencent/tdesign-vue-next#6995"><kbd>#6995</kbd></a>.</li>
</ul>

</details>

<p>🎚️ <a href="https://github.com/Tencent/tdesign-react/pull/4425" title="Tencent/tdesign-react#4425"><img src="assets/project/tencent--tdesign-react.svg" width="219" height="26" align="absmiddle" alt="Tencent/tdesign-react#4425"></a> &nbsp;<a href="https://github.com/Tencent/tdesign-react" title="Upstream stars for Tencent/tdesign-react"><kbd>⭐ <!--stars:Tencent/tdesign-react-->985<!--/stars--></kbd></a><br>
Restored two-handle Slider interactions for empty range values, preserving controlled behavior and scalar callbacks for explicit numeric inputs, with interaction regression tests.</p>

<p>🧩 <a href="https://github.com/Tencent/wujie" title="Tencent/wujie"><img src="assets/project/tencent--wujie.svg" width="122" height="26" align="absmiddle" alt="Tencent/wujie"></a> &nbsp;<a href="https://github.com/Tencent/wujie" title="Upstream stars for Tencent/wujie"><kbd>⭐ <!--stars:Tencent/wujie-->5.1k<!--/stars--></kbd></a><br>
Exposed <code>clearAssetsCache</code> in the React, Vue 2 and Vue 3 wrappers <a href="https://github.com/Tencent/wujie/pull/1113" title="Tencent/wujie#1113"><kbd>#1113</kbd></a>.</p>

<details>
<summary>1 more PR · Vue 2 wrapper</summary>

<ul>
  <li>Allowed parent styles to apply without a registration warning by removing the reserved <code>style</code> prop declaration <a href="https://github.com/Tencent/wujie/pull/1105" title="Tencent/wujie#1105"><kbd>#1105</kbd></a>.</li>
</ul>

</details>

<p>🎨 <a href="https://github.com/DouyinFE/semi-design/pull/3352" title="DouyinFE/semi-design#3352"><img src="assets/project/douyinfe--semi-design.svg" width="222" height="26" align="absmiddle" alt="DouyinFE/semi-design#3352"></a> &nbsp;<a href="https://github.com/DouyinFE/semi-design" title="Upstream stars for DouyinFE/semi-design"><kbd>⭐ <!--stars:DouyinFE/semi-design-->10.6k<!--/stars--></kbd></a><br>
Made ESC close only the top-most modal, so stacked modals no longer collapse together.</p>

<p>📱 <a href="https://github.com/baidu/amis/pull/21529" title="baidu/amis#21529"><img src="assets/project/baidu--amis.svg" width="154" height="26" align="absmiddle" alt="baidu/amis#21529"></a> &nbsp;<a href="https://github.com/baidu/amis" title="Upstream stars for baidu/amis"><kbd>⭐ <!--stars:baidu/amis-->18.9k<!--/stars--></kbd></a><br>
Fixed mobile CityArea when restoring a county or county-level city with no district level. Added 18 component tests covering saved values, picker navigation, and output.</p>

<p>📊 <a href="https://github.com/antvis/G6/pull/7682" title="antvis/G6#7682"><img src="assets/project/antvis--g6.svg" width="146" height="26" align="absmiddle" alt="antvis/G6#7682"></a> &nbsp;<a href="https://github.com/antvis/G6" title="Upstream stars for antvis/G6"><kbd>⭐ <!--stars:antvis/G6-->12.4k<!--/stars--></kbd></a><br>
Kept the full label scan on first render and limited subsequent collision checks to labels in the viewport. Added a zoom regression test.</p>

<p>🍒 <a href="https://github.com/Tencent/cherry-markdown" title="Tencent/cherry-markdown"><img src="assets/project/tencent--cherry-markdown.svg" width="213" height="26" align="absmiddle" alt="Tencent/cherry-markdown"></a> &nbsp;<a href="https://github.com/Tencent/cherry-markdown" title="Upstream stars for Tencent/cherry-markdown"><kbd>⭐ <!--stars:Tencent/cherry-markdown-->5.0k<!--/stars--></kbd></a><br>
Prevented late image callbacks from updating a destroyed previewer <a href="https://github.com/Tencent/cherry-markdown/pull/1871" title="Tencent/cherry-markdown#1871"><kbd>#1871</kbd></a>.</p>

<details>
<summary>1 more PR · toolbar layout</summary>

<ul>
  <li>Centered toolbar menu icons and text across font sizes and wrapped labels <a href="https://github.com/Tencent/cherry-markdown/pull/1898" title="Tencent/cherry-markdown#1898"><kbd>#1898</kbd></a>.</li>
</ul>

</details>

<p>📦 <a href="https://github.com/pnpm/pnpm/pull/14708" title="pnpm/pnpm#14708"><img src="assets/project/pnpm--pnpm.svg" width="161" height="26" align="absmiddle" alt="pnpm/pnpm#14708"></a> &nbsp;<a href="https://github.com/pnpm/pnpm" title="Upstream stars for pnpm/pnpm"><kbd>⭐ <!--stars:pnpm/pnpm-->37.2k<!--/stars--></kbd></a><br>
Stopped emitting empty package authors in SBOM documents.</p>

<p>⚡ <a href="https://github.com/chakra-ui/chakra-ui/pull/10979" title="chakra-ui/chakra-ui#10979"><img src="assets/project/chakra-ui--chakra-ui.svg" width="207" height="26" align="absmiddle" alt="chakra-ui/chakra-ui#10979"></a> &nbsp;<a href="https://github.com/chakra-ui/chakra-ui" title="Upstream stars for chakra-ui/chakra-ui"><kbd>⭐ <!--stars:chakra-ui/chakra-ui-->40.8k<!--/stars--></kbd></a><br>
Gave the file-upload delete trigger a proper disabled style.</p>

<p>🐜 <a href="https://github.com/ant-design/ant-design/pull/59173" title="ant-design/ant-design#59173"><img src="assets/project/ant-design--ant-design.svg" width="226" height="26" align="absmiddle" alt="ant-design/ant-design#59173"></a> &nbsp;<a href="https://github.com/ant-design/ant-design" title="Upstream stars for ant-design/ant-design"><kbd>⭐ <!--stars:ant-design/ant-design-->100.5k<!--/stars--></kbd></a><br>
Fixed the Chinese contribution guide to link the English locale list in its i18n step, so contributors update both locale lists.</p>

<p>🗺️ <a href="https://github.com/open-city-ai/haidian" title="open-city-ai/haidian"><img src="assets/project/open-city-ai--haidian.svg" width="164" height="26" align="absmiddle" alt="open-city-ai/haidian"></a> &nbsp;<a href="https://github.com/open-city-ai/haidian" title="Upstream stars for open-city-ai/haidian"><kbd>⭐ <!--stars:open-city-ai/haidian-->418<!--/stars--></kbd></a><br>
Delivered a 41-file bilingual civic-data package for repository intake <a href="https://github.com/open-city-ai/haidian/pull/2540" title="open-city-ai/haidian#2540"><kbd>#2540</kbd></a>.</p>

<details>
<summary>Case notes · 2 more PRs</summary>

<p>27 merged PRs in this project.</p>

<p><strong>🥇 Complete delivery · bilingual formal submission</strong></p>

<p><strong>Problem</strong> · A civic-data submission needed a complete, reviewable package rather than an unsupported concept.</p>

<p><strong>Contribution</strong> · I delivered a scoped 41-file bilingual package spanning narrative, offline HTML/PDF, GeoJSON, metrics, sources, a manifest, and deterministic self-checks, while marking provisional geometry and non-endorsement boundaries.</p>

<p><strong>Acceptance scope</strong> · The repository accepted the package for intake. Gallery publication and government endorsement are separate decisions.</p>

<p><strong>🪟 Windows portability · import and worker locking</strong></p>

<p><strong>Problem</strong> · An unconditional <code>fcntl</code> import stopped two test modules from being collected on Windows, and worker-lock contention needed consistent cross-platform semantics.</p>

<p><strong>Contribution</strong> · I reproduced the failure, introduced the guarded POSIX and Windows lock path, and added the initial regression. Maintainer review then corrected the production file-open path and strengthened its test; the previously uncollectable target suite passed 21/21 tests.</p>

<p><strong>PR</strong> · <a href="https://github.com/open-city-ai/haidian/pull/3859" title="open-city-ai/haidian#3859"><kbd>open-city-ai/haidian#3859</kbd></a></p>

<p><strong>⚖️ Review semantics · blockers versus future follow-ups</strong></p>

<p><strong>Problem</strong> · A flat review-action list converted future conditions into immediate change requests, creating an intake loop that compliant edits could not close.</p>

<p><strong>Contribution</strong> · I introduced explicit non-blocking follow-ups with trigger and owner fields, invalidated legacy review caches, and kept current or malformed repairs fail-closed with focused regression coverage.</p>

<p><strong>PR</strong> · <a href="https://github.com/open-city-ai/haidian/pull/3982" title="open-city-ai/haidian#3982"><kbd>open-city-ai/haidian#3982</kbd></a>; the original blocked head was re-reviewed and merged without weakening existing gates.</p>

</details>

### 🗺️ Contribution map

<details>
<summary><strong>🗺️ Explore contributions by area</strong></summary>

| Area | Project | Status | Selected work |
|---|---|---|---|
| 🎓 **Interactive learning tooling** | [grafana/grafana-pathfinder-app](https://github.com/grafana/grafana-pathfinder-app) | `31 PRs · 31 merged` | Block editor bulk actions, coda VM lifecycle, docs retrieval, Windows check-runner fixes, and lint plus e2e coverage |
| 🏙️ **Civic data delivery** | [open-city-ai/haidian](https://github.com/open-city-ai/haidian) | `28 PRs · 27 merged` | Structured submissions, geometry sources, deterministic artifacts, review semantics, and a CJK font screenshot regression |
| 🤖 **AI agent systems** | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) · [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) | `10 merged · 2 open` | Windows event-loop compatibility, tool data-block replay, post-checkout commit safety, and MCP registration and status fixes merged. Open PRs cover model selection and session titles |
| 🧩 **Frontend component ecosystems** | [ant-design/ant-design](https://github.com/ant-design/ant-design) · [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) · [DouyinFE/semi-design](https://github.com/DouyinFE/semi-design) · [alibaba/hooks](https://github.com/alibaba/hooks) · [nuxt/ui](https://github.com/nuxt/ui) · [Tencent/tdesign-vue-next](https://github.com/Tencent/tdesign-vue-next) · [Tencent/cherry-markdown](https://github.com/Tencent/cherry-markdown) · [mui/material-ui](https://github.com/mui/material-ui) · [ant-design/x](https://github.com/ant-design/x) | `16 merged · 6 open` | AI request loading state, i18n guide links, modal stacking, ref types, infinite-scroll cancellation, storage documentation, input and selection behavior, toolbar alignment, and upload triggers |
| 🔍 **Code review tooling** | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | `6 PRs · 5 merged` | Pug and Jinja support, atomic report writes, unknown config-field preservation, and mobile viewer wrapping merged |
| 🔐 **AI safety & evaluation** | [microsoft/PyRIT](https://github.com/microsoft/PyRIT) · [wandb/rai-toolkit](https://github.com/wandb/rai-toolkit) | `2 merged` | Feedback-dialog restore after secret confirmation; explicit adapter call-time options |
| 🛠️ **Web & build tooling** | [pnpm/pnpm](https://github.com/pnpm/pnpm) · [crxjs/chrome-extension-tools](https://github.com/crxjs/chrome-extension-tools) · [storybookjs/storybook](https://github.com/storybookjs/storybook) · [parcel-bundler/parcel](https://github.com/parcel-bundler/parcel) · [web-infra-dev/rsdoctor](https://github.com/web-infra-dev/rsdoctor) · [ant-design/ant-design-cli](https://github.com/ant-design/ant-design-cli) | `7 merged · 1 open` | JSX-in-.js analysis, SBOM, sourcemap paths, bundle-size filters and sorting, and Next.js-Vite resolution fixes merged; resolver BOM parsing fix remains open |
| 💻 **Desktop UX** | [desktop/desktop](https://github.com/desktop/desktop) · [kando-menu/kando](https://github.com/kando-menu/kando) | `1 merged · 1 open` | WebSocket message action merged; pull-request suggestion fix remains open |
| 🧠 **Agent memory & Node.js** | [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | `2 merged · 4 open` | Auto-Sync documentation and [Knowledge logger time zone alignment](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1272) merged. Open PRs cover Gateway lifecycle, proxy preservation, SQLite filtering, and store initialization |
| 📱 **Cross-end frontend** | [NervJS/taro](https://github.com/NervJS/taro) · [NervJS/taro-docs](https://github.com/NervJS/taro-docs) | `8 merged · 1 open` | Shared CSS output, image centering, typings, swan input, and RN upload plus Babel preset fixes merged; documentation update remains open |
| 🖥️ **Agent desktop UI** | [bytedance/UI-TARS-desktop](https://github.com/bytedance/UI-TARS-desktop) | `8 open` | Agent server streaming, MCP initialization, device actions, and workspace search ordering |
| 📖 **Knowledge & RAG** | [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | `6 merged · 2 open` | Wiki MCP structured content, container lookup errors, CLI pagination, Markdown caret handling, and PDF numeric-row preservation merged; open PRs address spreadsheet previews and SQL uploads |
| 🧭 **Search & coordinates** | [organicmaps/organicmaps](https://github.com/organicmaps/organicmaps) | `1 open` | C++ search behavior for space-separated DMS coordinates |

</details>

### 🚀 Open pull requests

<details>
  <summary><strong>Model and agent SDKs · selected open PRs</strong></summary>

- **Kimi Agent SDK** — proposes rejecting pending Node SDK requests when the CLI exits before replying. [MoonshotAI/kimi-agent-sdk#227](https://github.com/MoonshotAI/kimi-agent-sdk/pull/227)
- **DeepSeek Recipe** — proposes preserving custom tool names in the Responses encoding and decoding demo. [deepseek-ai/deepseek-recipe#22](https://github.com/deepseek-ai/deepseek-recipe/pull/22)
- **GLM-OCR** — proposes reporting OCR errors from the CLI and preserving existing output files on failure. [zai-org/GLM-OCR#248](https://github.com/zai-org/GLM-OCR/pull/248)

</details>

<details>
  <summary><strong>🤖 AI agent systems · 16 open PRs</strong></summary>

  - [TencentCloud/TencentDB-Agent-Memory#1383](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1383): terminate the Gateway process tree on Windows.
  - [TencentCloud/TencentDB-Agent-Memory#1173](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1173): honor <code>recordIds</code> filtering in the SQLite L1 query path.
  - [TencentCloud/TencentDB-Agent-Memory#1172](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1172): self-heal the store-init cache after failed initialization or a closed store.
  - [TencentCloud/TencentDB-Agent-Memory#1171](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1171): keep Node's global proxy dispatcher intact while loading <code>undici@8</code>.
  - [bytedance/UI-TARS-desktop#1982](https://github.com/bytedance/UI-TARS-desktop/pull/1982): reject existing move destinations in the MCP filesystem server.
  - [bytedance/UI-TARS-desktop#1981](https://github.com/bytedance/UI-TARS-desktop/pull/1981): allow recursive directory creation in the MCP filesystem server.
  - [bytedance/UI-TARS-desktop#1979](https://github.com/bytedance/UI-TARS-desktop/pull/1979): preserve literal edit replacement text in the MCP filesystem server.
  - [bytedance/UI-TARS-desktop#1961](https://github.com/bytedance/UI-TARS-desktop/pull/1961): prioritize source workspace results in the contextual selector.
  - [bytedance/UI-TARS-desktop#1960](https://github.com/bytedance/UI-TARS-desktop/pull/1960): surface MCP agent initialization failures.
  - [bytedance/UI-TARS-desktop#1959](https://github.com/bytedance/UI-TARS-desktop/pull/1959): add default search exclusions to the MCP filesystem server.
  - [bytedance/UI-TARS-desktop#1958](https://github.com/bytedance/UI-TARS-desktop/pull/1958): await asynchronous ADB device actions.
  - [bytedance/UI-TARS-desktop#1957](https://github.com/bytedance/UI-TARS-desktop/pull/1957): release the exclusive slot when agent-server stream startup fails.
  - [QwenLM/qwen-code#12484](https://github.com/QwenLM/qwen-code/pull/12484): explain discontinued qwen-oauth typed model selections.
  - [QwenLM/qwen-code#10580](https://github.com/QwenLM/qwen-code/pull/10580): localize untitled session search in the VS Code integration.
  - [Tencent/WeKnora#3592](https://github.com/Tencent/WeKnora/pull/3592): prevent large spreadsheet preview crashes.
  - [Tencent/WeKnora#3499](https://github.com/Tencent/WeKnora/pull/3499): accept SQL uploads and route them through MarkItDown.
</details>

<details>
  <summary><strong>📱 Cross-end and domestic frontend · 4 open PRs</strong></summary>

  - [Tencent/vConsole#739](https://github.com/Tencent/vConsole/pull/739): guard reserved request IDs against prototype pollution in the Network panel.
  - [Tencent/vConsole#737](https://github.com/Tencent/vConsole/pull/737): restore inherited event properties in log output.
  - [baidu/amis#21525](https://github.com/baidu/amis/pull/21525): allow spaces in table quick-edit inputs.
  - [baidu/amis#21517](https://github.com/baidu/amis/pull/21517): restore list order on drag reset.
</details>

<details>
  <summary><strong>🛠️ Frontend platforms and tooling · 8 open PRs</strong></summary>

  - [TanStack/router#8438](https://github.com/TanStack/router/pull/8438): hydrate route error components consistently in the Solid router.
  - [TanStack/router#8283](https://github.com/TanStack/router/pull/8283): reject non-ok JSON server function responses.
  - [radix-ui/primitives#4145](https://github.com/radix-ui/primitives/pull/4145): prevent Escape from dismissing the underlying layer.
  - [radix-ui/primitives#4142](https://github.com/radix-ui/primitives/pull/4142): finish toast swipes when pointer capture is lost.
  - [adobe/react-spectrum#10629](https://github.com/adobe/react-spectrum/pull/10629): use the document viewport for page-scrolling LoadMoreItems.
  - [adobe/react-spectrum#10619](https://github.com/adobe/react-spectrum/pull/10619): support disabling entire listboxes.
  - [adobe/react-spectrum#10596](https://github.com/adobe/react-spectrum/pull/10596): preserve the active FocusScope when a sibling unmounts.
  - [adobe/react-spectrum#10595](https://github.com/adobe/react-spectrum/pull/10595): scope ariaHideOutside to the target document.
</details>

<sub>…plus more PRs across MiniMax agent ecosystems, denoland/std, parcel, desktop/desktop, payloadcms, continue, OpenViking, and other ecosystems — the auto-refreshed 📊 Full footprint below tracks every upstream project.</sub>

### 📊 Full footprint

<!--START_SECTION:oss-footprint-->
| Project | ⭐ | PRs | ✅ Merged | 🚀 Open |
|:---|:---:|:---:|:---:|:---:|
| **Total across 162 upstream projects** |  | **403** | **196** | **144** |

<details>
<summary><strong>✅ 75 projects with merged PRs</strong></summary>

| Project | ⭐ | PRs | ✅ Merged | 🚀 Open |
|:---|:---:|:---:|:---:|:---:|
| [`grafana/grafana-pathfinder-app`](https://github.com/grafana/grafana-pathfinder-app) | 24 | 31 | 31 | 0 |
| [`open-city-ai/haidian`](https://github.com/open-city-ai/haidian) | 418 | 28 | 27 | 0 |
| [`Tencent/teamai-cli`](https://github.com/Tencent/teamai-cli) | 6056 | 11 | 9 | 0 |
| [`PKU-YuanGroup/OpenAI4S`](https://github.com/PKU-YuanGroup/OpenAI4S) | 680 | 10 | 9 | 0 |
| [`NervJS/taro`](https://github.com/NervJS/taro) | 37779 | 8 | 8 | 0 |
| [`QwenLM/qwen-code`](https://github.com/QwenLM/qwen-code) | 31307 | 12 | 8 | 2 |
| [`Tencent/WeKnora`](https://github.com/Tencent/WeKnora) | 39360 | 11 | 6 | 2 |
| [`alibaba/open-code-review`](https://github.com/alibaba/open-code-review) | 59252 | 6 | 5 | 0 |
| [`Tencent/tdesign-vue-next`](https://github.com/Tencent/tdesign-vue-next) | 2215 | 5 | 4 | 1 |
| [`michaelegner/architecture-intelligence-platform`](https://github.com/michaelegner/architecture-intelligence-platform) | 9 | 4 | 4 | 0 |
| [`volcengine/OpenViking`](https://github.com/volcengine/OpenViking) | 43554 | 5 | 3 | 1 |
| [`alibaba/hooks`](https://github.com/alibaba/hooks) | 14987 | 4 | 3 | 1 |
| [`web-infra-dev/rsdoctor`](https://github.com/web-infra-dev/rsdoctor) | 1156 | 3 | 3 | 0 |
| [`agentscope-ai/agentscope`](https://github.com/agentscope-ai/agentscope) | 37447 | 3 | 2 | 0 |
| [`TencentCloud/TencentDB-Agent-Memory`](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31459 | 8 | 2 | 4 |
| [`Tencent/omi`](https://github.com/Tencent/omi) | 13289 | 2 | 2 | 0 |
| [`antvis/G2`](https://github.com/antvis/G2) | 12687 | 2 | 2 | 0 |
| [`antvis/G6`](https://github.com/antvis/G6) | 12424 | 3 | 2 | 1 |
| [`wxt-dev/wxt`](https://github.com/wxt-dev/wxt) | 10848 | 3 | 2 | 1 |
| [`bytedance/xgplayer`](https://github.com/bytedance/xgplayer) | 9322 | 4 | 2 | 0 |
| [`bytedance/flowgram.ai`](https://github.com/bytedance/flowgram.ai) | 8645 | 4 | 2 | 2 |
| [`nuxt/ui`](https://github.com/nuxt/ui) | 7139 | 2 | 2 | 0 |
| [`Tencent/wujie`](https://github.com/Tencent/wujie) | 5073 | 2 | 2 | 0 |
| [`Tencent/cherry-markdown`](https://github.com/Tencent/cherry-markdown) | 4955 | 2 | 2 | 0 |
| [`snapotter-hq/SnapOtter`](https://github.com/snapotter-hq/SnapOtter) | 3087 | 2 | 2 | 0 |
| [`reticlehq/reticle`](https://github.com/reticlehq/reticle) | 1360 | 2 | 2 | 0 |
| [`Tencent/tdesign-common`](https://github.com/Tencent/tdesign-common) | 197 | 2 | 2 | 0 |
| [`ant-design/ant-design`](https://github.com/ant-design/ant-design) | 100546 | 1 | 1 | 0 |
| [`mui/material-ui`](https://github.com/mui/material-ui) | 99479 | 1 | 1 | 0 |
| [`storybookjs/storybook`](https://github.com/storybookjs/storybook) | 91963 | 4 | 1 | 0 |
| [`cline/cline`](https://github.com/cline/cline) | 72184 | 1 | 1 | 0 |
| [`chakra-ui/chakra-ui`](https://github.com/chakra-ui/chakra-ui) | 40791 | 1 | 1 | 0 |
| [`CopilotKit/CopilotKit`](https://github.com/CopilotKit/CopilotKit) | 39244 | 1 | 1 | 0 |
| [`pnpm/pnpm`](https://github.com/pnpm/pnpm) | 37246 | 2 | 1 | 0 |
| [`mantinedev/mantine`](https://github.com/mantinedev/mantine) | 32101 | 1 | 1 | 0 |
| [`eslint/eslint`](https://github.com/eslint/eslint) | 27716 | 1 | 1 | 0 |
| [`youzan/vant`](https://github.com/youzan/vant) | 24437 | 2 | 1 | 1 |
| [`meta/lexical`](https://github.com/meta/lexical) | 24091 | 2 | 1 | 1 |
| [`camsong/You-Dont-Need-jQuery`](https://github.com/camsong/You-Dont-Need-jQuery) | 20122 | 1 | 1 | 0 |
| [`eggjs/egg`](https://github.com/eggjs/egg) | 18989 | 1 | 1 | 0 |
| [`baidu/amis`](https://github.com/baidu/amis) | 18897 | 3 | 1 | 2 |
| [`langchain-ai/langchainjs`](https://github.com/langchain-ai/langchainjs) | 18395 | 2 | 1 | 1 |
| [`Tencent/BrowserSkill`](https://github.com/Tencent/BrowserSkill) | 11052 | 1 | 1 | 0 |
| [`DouyinFE/semi-design`](https://github.com/DouyinFE/semi-design) | 10550 | 2 | 1 | 1 |
| [`gridstack/gridstack.js`](https://github.com/gridstack/gridstack.js) | 9269 | 1 | 1 | 0 |
| [`dequelabs/axe-core`](https://github.com/dequelabs/axe-core) | 8008 | 1 | 1 | 0 |
| [`Tencent/AI-Infra-Guard`](https://github.com/Tencent/AI-Infra-Guard) | 7935 | 1 | 1 | 0 |
| [`antvis/Infographic`](https://github.com/antvis/Infographic) | 7248 | 2 | 1 | 1 |
| [`kando-menu/kando`](https://github.com/kando-menu/kando) | 6767 | 1 | 1 | 0 |
| [`conorbronsdon/avoid-ai-writing`](https://github.com/conorbronsdon/avoid-ai-writing) | 6671 | 1 | 1 | 0 |
| [`callstack/agent-device`](https://github.com/callstack/agent-device) | 5700 | 1 | 1 | 0 |
| [`microsoft/PyRIT`](https://github.com/microsoft/PyRIT) | 5338 | 1 | 1 | 0 |
| [`tencentmusic/supersonic`](https://github.com/tencentmusic/supersonic) | 5216 | 1 | 1 | 0 |
| [`ant-design/x`](https://github.com/ant-design/x) | 4878 | 5 | 1 | 3 |
| [`crxjs/chrome-extension-tools`](https://github.com/crxjs/chrome-extension-tools) | 4191 | 1 | 1 | 0 |
| [`Tencent/tdesign-miniprogram`](https://github.com/Tencent/tdesign-miniprogram) | 1815 | 3 | 1 | 0 |
| [`astral-sh/ruff-vscode`](https://github.com/astral-sh/ruff-vscode) | 1689 | 1 | 1 | 0 |
| [`add2cal/add-to-calendar-button`](https://github.com/add2cal/add-to-calendar-button) | 1491 | 1 | 1 | 0 |
| [`libredb/libredb-studio`](https://github.com/libredb/libredb-studio) | 1406 | 1 | 1 | 0 |
| [`Tencent/tdesign-react`](https://github.com/Tencent/tdesign-react) | 985 | 4 | 1 | 2 |
| [`react-component/select`](https://github.com/react-component/select) | 940 | 2 | 1 | 1 |
| [`PostHog/posthog-js`](https://github.com/PostHog/posthog-js) | 727 | 1 | 1 | 0 |
| [`Tencent/tdesign-mobile-vue`](https://github.com/Tencent/tdesign-mobile-vue) | 442 | 1 | 1 | 0 |
| [`OpsiMate/OpsiMate`](https://github.com/OpsiMate/OpsiMate) | 308 | 1 | 1 | 0 |
| [`ant-design/ant-design-cli`](https://github.com/ant-design/ant-design-cli) | 266 | 1 | 1 | 0 |
| [`VisActor/VRender`](https://github.com/VisActor/VRender) | 264 | 1 | 1 | 0 |
| [`agentic-ai-java/argi`](https://github.com/agentic-ai-java/argi) | 162 | 1 | 1 | 0 |
| [`wandb/rai-toolkit`](https://github.com/wandb/rai-toolkit) | 46 | 1 | 1 | 0 |
| [`ant-design/x-markdown-mini`](https://github.com/ant-design/x-markdown-mini) | 33 | 1 | 1 | 0 |
| [`NimbleBrainInc/nimblebrain`](https://github.com/NimbleBrainInc/nimblebrain) | 30 | 1 | 1 | 0 |
| [`KnobanLabs/MeshCore-Desktop`](https://github.com/KnobanLabs/MeshCore-Desktop) | 11 | 1 | 1 | 0 |
| [`Tnsor-Labs/brokoli`](https://github.com/Tnsor-Labs/brokoli) | 8 | 1 | 1 | 0 |
| [`AubaidFarrukh/smart-retry`](https://github.com/AubaidFarrukh/smart-retry) | 2 | 1 | 1 | 0 |
| [`exactml/marginal`](https://github.com/exactml/marginal) | 2 | 1 | 1 | 0 |
| [`theaiteam-dev/conduit`](https://github.com/theaiteam-dev/conduit) | 0 | 1 | 1 | 0 |

</details>

<details>
<summary><strong>🧾 87 projects with open PRs or PRs closed without merge</strong></summary>

| Project | ⭐ | PRs | ✅ Merged | 🚀 Open |
|:---|:---:|:---:|:---:|:---:|
| [`bytedance/UI-TARS-desktop`](https://github.com/bytedance/UI-TARS-desktop) | 39609 | 9 | 0 | 8 |
| [`MiniMax-AI/skills`](https://github.com/MiniMax-AI/skills) | 14004 | 5 | 0 | 5 |
| [`adobe/react-spectrum`](https://github.com/adobe/react-spectrum) | 16130 | 4 | 0 | 4 |
| [`MiniMax-AI/Mini-Agent`](https://github.com/MiniMax-AI/Mini-Agent) | 3086 | 4 | 0 | 4 |
| [`MiniMax-AI/MiniMax-MCP-JS`](https://github.com/MiniMax-AI/MiniMax-MCP-JS) | 132 | 4 | 0 | 4 |
| [`Tencent/vConsole`](https://github.com/Tencent/vConsole) | 17552 | 3 | 0 | 3 |
| [`freshframework/fresh`](https://github.com/freshframework/fresh) | 13771 | 3 | 0 | 3 |
| [`alibaba/formily`](https://github.com/alibaba/formily) | 12597 | 3 | 0 | 3 |
| [`didi/LogicFlow`](https://github.com/didi/LogicFlow) | 11807 | 3 | 0 | 3 |
| [`huggingface/chat-ui`](https://github.com/huggingface/chat-ui) | 11075 | 4 | 0 | 3 |
| [`ecomfe/zrender`](https://github.com/ecomfe/zrender) | 6317 | 3 | 0 | 3 |
| [`arco-design/arco-design`](https://github.com/arco-design/arco-design) | 5788 | 3 | 0 | 3 |
| [`denoland/std`](https://github.com/denoland/std) | 3558 | 3 | 0 | 3 |
| [`MiniMax-AI/cli`](https://github.com/MiniMax-AI/cli) | 2276 | 6 | 0 | 3 |
| [`payloadcms/payload`](https://github.com/payloadcms/payload) | 46224 | 2 | 0 | 2 |
| [`radix-ui/primitives`](https://github.com/radix-ui/primitives) | 19848 | 2 | 0 | 2 |
| [`TanStack/router`](https://github.com/TanStack/router) | 15518 | 2 | 0 | 2 |
| [`MoonshotAI/kimi-cli`](https://github.com/MoonshotAI/kimi-cli) | 11383 | 3 | 0 | 2 |
| [`alibaba/x-render`](https://github.com/alibaba/x-render) | 7847 | 2 | 0 | 2 |
| [`zai-org/GLM-OCR`](https://github.com/zai-org/GLM-OCR) | 7628 | 2 | 0 | 2 |
| [`zai-org/GLM-4`](https://github.com/zai-org/GLM-4) | 7084 | 2 | 0 | 2 |
| [`antvis/X6`](https://github.com/antvis/X6) | 6783 | 2 | 0 | 2 |
| [`deepseek-ai/deepseek-recipe`](https://github.com/deepseek-ai/deepseek-recipe) | 2972 | 4 | 0 | 2 |
| [`Tencent/WeSmartFlow`](https://github.com/Tencent/WeSmartFlow) | 1065 | 2 | 0 | 2 |
| [`MoonshotAI/kimi-agent-sdk`](https://github.com/MoonshotAI/kimi-agent-sdk) | 586 | 2 | 0 | 2 |
| [`MiniMax-AI/OpenAgentCore`](https://github.com/MiniMax-AI/OpenAgentCore) | 366 | 2 | 0 | 2 |
| [`parcel-bundler/parcel`](https://github.com/parcel-bundler/parcel) | 44032 | 1 | 0 | 1 |
| [`streamich/react-use`](https://github.com/streamich/react-use) | 43970 | 1 | 0 | 1 |
| [`continuedev/continue`](https://github.com/continuedev/continue) | 36654 | 1 | 0 | 1 |
| [`floating-ui/floating-ui`](https://github.com/floating-ui/floating-ui) | 32946 | 1 | 0 | 1 |
| [`alibaba/page-agent`](https://github.com/alibaba/page-agent) | 29805 | 2 | 0 | 1 |
| [`tailwindlabs/headlessui`](https://github.com/tailwindlabs/headlessui) | 28858 | 1 | 0 | 1 |
| [`OtterMind/Chat2DB`](https://github.com/OtterMind/Chat2DB) | 28389 | 1 | 0 | 1 |
| [`zai-org/Open-AutoGLM`](https://github.com/zai-org/Open-AutoGLM) | 26751 | 1 | 0 | 1 |
| [`browserbase/stagehand`](https://github.com/browserbase/stagehand) | 26297 | 1 | 0 | 1 |
| [`ag-ui-protocol/ag-ui`](https://github.com/ag-ui-protocol/ag-ui) | 22846 | 1 | 0 | 1 |
| [`desktop/desktop`](https://github.com/desktop/desktop) | 22209 | 1 | 0 | 1 |
| [`QwenLM/Qwen-Agent`](https://github.com/QwenLM/Qwen-Agent) | 17330 | 1 | 0 | 1 |
| [`organicmaps/organicmaps`](https://github.com/organicmaps/organicmaps) | 16299 | 1 | 0 | 1 |
| [`lynx-family/lynx`](https://github.com/lynx-family/lynx) | 15322 | 1 | 0 | 1 |
| [`alibaba/spring-ai-alibaba`](https://github.com/alibaba/spring-ai-alibaba) | 11243 | 1 | 0 | 1 |
| [`evidence-dev/evidence`](https://github.com/evidence-dev/evidence) | 7186 | 1 | 0 | 1 |
| [`jd-opensource/nutui`](https://github.com/jd-opensource/nutui) | 6518 | 1 | 0 | 1 |
| [`jd-opensource/micro-app`](https://github.com/jd-opensource/micro-app) | 6261 | 1 | 0 | 1 |
| [`coze-dev/coze-loop`](https://github.com/coze-dev/coze-loop) | 5819 | 1 | 0 | 1 |
| [`web-infra-dev/modern.js`](https://github.com/web-infra-dev/modern.js) | 5056 | 1 | 0 | 1 |
| [`Tencent/tmagic-editor`](https://github.com/Tencent/tmagic-editor) | 4970 | 1 | 0 | 1 |
| [`alibaba/ChatUI`](https://github.com/alibaba/ChatUI) | 4469 | 1 | 0 | 1 |
| [`zai-org/GLM-4.5`](https://github.com/zai-org/GLM-4.5) | 4431 | 1 | 0 | 1 |
| [`VisActor/VTable`](https://github.com/VisActor/VTable) | 3698 | 1 | 0 | 1 |
| [`arco-design/arco-design-vue`](https://github.com/arco-design/arco-design-vue) | 3128 | 1 | 0 | 1 |
| [`opentiny/tiny-engine`](https://github.com/opentiny/tiny-engine) | 2791 | 1 | 0 | 1 |
| [`antvis/S2`](https://github.com/antvis/S2) | 1699 | 1 | 0 | 1 |
| [`MiniMax-AI/MiniMax-MCP`](https://github.com/MiniMax-AI/MiniMax-MCP) | 1619 | 1 | 0 | 1 |
| [`react-component/table`](https://github.com/react-component/table) | 1373 | 1 | 0 | 1 |
| [`MiniMax-AI/OpenRoom`](https://github.com/MiniMax-AI/OpenRoom) | 1273 | 1 | 0 | 1 |
| [`Tencent/tdesign-vue`](https://github.com/Tencent/tdesign-vue) | 1036 | 1 | 0 | 1 |
| [`XiaoMi/hiui`](https://github.com/XiaoMi/hiui) | 881 | 1 | 0 | 1 |
| [`zai-org/Synapse`](https://github.com/zai-org/Synapse) | 569 | 1 | 0 | 1 |
| [`MetaGLM/zhipuai-sdk-python-v4`](https://github.com/MetaGLM/zhipuai-sdk-python-v4) | 198 | 1 | 0 | 1 |
| [`DSpace/dspace-angular`](https://github.com/DSpace/dspace-angular) | 183 | 1 | 0 | 1 |
| [`zai-org/zcode-plugins`](https://github.com/zai-org/zcode-plugins) | 172 | 2 | 0 | 1 |
| [`NervJS/taro-project-templates`](https://github.com/NervJS/taro-project-templates) | 92 | 1 | 0 | 1 |
| [`MetaGLM/zhipuai-sdk-nodejs-v4`](https://github.com/MetaGLM/zhipuai-sdk-nodejs-v4) | 64 | 1 | 0 | 1 |
| [`NervJS/taro-docs`](https://github.com/NervJS/taro-docs) | 32 | 1 | 0 | 1 |
| [`alibaba/loongsuite-js`](https://github.com/alibaba/loongsuite-js) | 26 | 1 | 0 | 1 |
| [`ChatGPTNextWeb/NextChat`](https://github.com/ChatGPTNextWeb/NextChat) | 88982 | 1 | 0 | 0 |
| [`vitejs/vite`](https://github.com/vitejs/vite) | 84609 | 1 | 0 | 0 |
| [`code-yeongyu/oh-my-openagent`](https://github.com/code-yeongyu/oh-my-openagent) | 71479 | 1 | 0 | 0 |
| [`TanStack/query`](https://github.com/TanStack/query) | 50912 | 1 | 0 | 0 |
| [`langchain-ai/langgraph`](https://github.com/langchain-ai/langgraph) | 46189 | 1 | 0 | 0 |
| [`trpc/trpc`](https://github.com/trpc/trpc) | 41092 | 1 | 0 | 0 |
| [`recharts/recharts`](https://github.com/recharts/recharts) | 27913 | 1 | 0 | 0 |
| [`vitest-dev/vitest`](https://github.com/vitest-dev/vitest) | 17743 | 2 | 0 | 0 |
| [`typescript-eslint/typescript-eslint`](https://github.com/typescript-eslint/typescript-eslint) | 16492 | 4 | 0 | 0 |
| [`umijs/umi`](https://github.com/umijs/umi) | 16056 | 1 | 0 | 0 |
| [`assistant-ui/assistant-ui`](https://github.com/assistant-ui/assistant-ui) | 13624 | 1 | 0 | 0 |
| [`deepseek-ai/DeepEP`](https://github.com/deepseek-ai/DeepEP) | 10513 | 1 | 0 | 0 |
| [`ant-design/pro-components`](https://github.com/ant-design/pro-components) | 4869 | 2 | 0 | 0 |
| [`npmx-dev/npmx.dev`](https://github.com/npmx-dev/npmx.dev) | 3687 | 3 | 0 | 0 |
| [`eclipse-paho/paho.mqtt.golang`](https://github.com/eclipse-paho/paho.mqtt.golang) | 3137 | 1 | 0 | 0 |
| [`Gamote/lottie-react`](https://github.com/Gamote/lottie-react) | 970 | 1 | 0 | 0 |
| [`w3c/aria`](https://github.com/w3c/aria) | 759 | 1 | 0 | 0 |
| [`web-infra-dev/rstest`](https://github.com/web-infra-dev/rstest) | 527 | 2 | 0 | 0 |
| [`astral-sh/ty-vscode`](https://github.com/astral-sh/ty-vscode) | 387 | 1 | 0 | 0 |
| [`pnpm/pnpm.io`](https://github.com/pnpm/pnpm.io) | 313 | 1 | 0 | 0 |
| [`backblaze-labs/b2-mcp`](https://github.com/backblaze-labs/b2-mcp) | 50 | 1 | 0 | 0 |

</details>
<!--END_SECTION:oss-footprint-->

## Contact

[z1403594118@gmail.com](mailto:z1403594118@gmail.com) · [dvd@linux.do](mailto:dvd@linux.do)

## 📈 GitHub activity

<details open>
<summary>Contribution calendars, streak and trophies</summary>

<p align="center">
  <picture class="trophy-card">
    <source media="(prefers-color-scheme: dark)" srcset="assets/trophy-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/trophy-light.svg">
    <img src="assets/trophy-light.svg" width="100%" alt="GitHub achievement trophies for dvd233, theme-aware">
  </picture>
</p>

<p align="center">
  <picture class="streak-card">
    <source media="(prefers-color-scheme: dark)" srcset="assets/streak-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/streak-light.svg">
    <img src="assets/streak-light.svg" alt="GitHub contribution streak for dvd233, theme-aware">
  </picture>
</p>

<p align="center">
  <picture class="isocalendar-card">
    <source media="(prefers-color-scheme: dark)" srcset="assets/metrics-isocalendar-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/metrics-isocalendar-light.svg">
    <img src="assets/metrics-isocalendar-light.svg" width="100%" alt="Isometric contribution calendar for dvd233 in spectral colors, theme-aware">
  </picture>
</p>

<p align="center">
  <picture class="contribution-snake">
    <source class="contribution-snake-source" media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dvd233/dvd233/output/github-contribution-grid-snake-dark.svg">
    <source class="contribution-snake-source" media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dvd233/dvd233/output/github-contribution-grid-snake.svg">
    <img class="contribution-snake" src="assets/spectral-snake-fallback.svg" width="100%" alt="Animated GitHub contribution snake generated from dvd233's public contribution calendar, with theme-aware spectral colors.">
  </picture>
</p>

</details>

<p align="center">
  <picture><source media="(max-width: 650px)" srcset="assets/footer-compact.svg"><img class="footer-card" src="assets/footer-card.svg" width="100%" alt="Animated spectral trace on a graduated 400 to 700 nanometre axis."></picture>
</p>
