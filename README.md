<p align="center">
  <a id="dvd--ai-full-stack-engineer"></a><picture>
    <source media="(prefers-reduced-motion: reduce) and (min-width: 1280px)" srcset="assets/spectral-intro.svg" width="846" height="131">
    <source media="(min-width: 1280px)" srcset="assets/spectral-intro.svg#motion" width="846" height="131">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 1079px)" srcset="assets/spectral-intro-compact.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/spectral-intro.svg">
    <source media="(max-width: 1079px)" srcset="assets/spectral-intro-compact.svg#motion">
    <img src="assets/spectral-intro.svg#motion" width="100%" align="top" alt="Hello, I’m dvd. AI Full-Stack Engineer. I build Java services and React workflow editors.">
  </picture><a name="hyperspectral-reconstruction-demo"></a><a href="https://cdn.jsdelivr.net/gh/dvd233/dvd233@23d05a9d5212d37684a810c4c28137d881070098/assets/demo-sanitized-1080p60-muted.mp4"><picture>
    <source media="(prefers-reduced-motion: reduce) and (min-width: 1280px)" srcset="assets/spectral-film-still.webp" width="846" height="345">
    <source media="(min-width: 1280px)" srcset="assets/spectral-film.webp" width="846" height="345">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 520px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 816px)" srcset="assets/spectral-film-mobile-still.webp">
    <source media="(prefers-reduced-motion: reduce) and (min-width: 521px) and (max-width: 767px), (prefers-reduced-motion: reduce) and (min-width: 817px) and (max-width: 1079px)" srcset="assets/spectral-film-medium-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/spectral-film-still.webp">
    <source media="(max-width: 520px), (min-width: 768px) and (max-width: 816px)" srcset="assets/spectral-film-mobile.webp">
    <source media="(min-width: 521px) and (max-width: 767px), (min-width: 817px) and (max-width: 1079px)" srcset="assets/spectral-film-medium.webp">
    <img src="assets/spectral-film.webp" width="100%" align="top" alt="Play the hyperspectral reconstruction demo. The camera view, peak band and spectrum follow pixel (301, 324). The outline tracks the strongest of 30 bands.">
  </picture></a>
</p>

[**Play**](https://cdn.jsdelivr.net/gh/dvd233/dvd233@23d05a9d5212d37684a810c4c28137d881070098/assets/demo-sanitized-1080p60-muted.mp4) · [Agents](#user-content-selected-engineering-work) · [Stack](#user-content-tech-stack) · [中文作品集](https://dvd233.github.io/read/) · [Mail](#user-content-contact)

I built a lightweight model that reconstructs **30 spectral bands from a single camera frame**. I prepared the dataset and built desktop tools to capture images, plot a pixel’s spectrum and save the results.<br>
<sub>Earlier private prototype · public demo. The source code and data remain private.</sub>

<details>
<summary><strong>Follow one pixel</strong> · 650&nbsp;nm to 540&nbsp;nm</summary>

Watch the scene change under the crosshair at `(301, 324)`. The signal peaks at **650&nbsp;nm** on the red figure and **540&nbsp;nm** on the green tile.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/dvd233/dvd233@23d05a9d5212d37684a810c4c28137d881070098/assets/demo-sanitized-1080p60-muted.mp4#t=1.46"><picture>
    <source media="(max-width: 670px), (min-width: 768px) and (max-width: 1079px)" srcset="assets/sample-650.webp" width="420">
    <img src="assets/sample-650.webp" width="49%" alt="At 1.46 seconds, compare the camera frame and pixel spectrum with the 540 and 650 nm reconstructions below. The peak is at 650 nm. Play from this point."></picture></a>
  <a href="https://cdn.jsdelivr.net/gh/dvd233/dvd233@23d05a9d5212d37684a810c4c28137d881070098/assets/demo-sanitized-1080p60-muted.mp4#t=4.13"><picture>
    <source media="(max-width: 670px), (min-width: 768px) and (max-width: 1079px)" srcset="assets/sample-540.webp" width="420">
    <img src="assets/sample-540.webp" width="49%" alt="At 4.13 seconds, compare the camera frame and pixel spectrum with the 540 and 650 nm reconstructions below. The peak is at 540 nm. Play from this point."></picture></a>
</p>

Select the red figure at **1.46 s** or the green tile at **4.13 s** to play the recording from that moment. The outline marks the strongest band in each frame.

[Full-size still](https://github.com/dvd233/dvd233/blob/cb92e3eb0c7bacf655d355e856b35d2cde9550f4/assets/demo-poster-1920x1080.png) · [GitHub animation · 23.4 MiB](https://github.com/dvd233/dvd233/blob/23d05a9d5212d37684a810c4c28137d881070098/assets/demo-loop.webp) · [Download MP4 · 3.45 MiB](https://github.com/dvd233/dvd233/raw/23d05a9d5212d37684a810c4c28137d881070098/assets/demo-sanitized-1080p60-muted.mp4) (1080p, 60 fps, silent)

</details>

## <a id="selected-engineering-work"></a>Agent reliability

**When should a tool stay connected?** In [Qwen Code](https://github.com/QwenLM/qwen-code/pull/12500), I fixed MCP discovery for servers that lack an optional method. HTTP 400 with JSON-RPC `-32601` keeps the tools available. HTTP 401 still disconnects the client. [Connection tests](https://github.com/QwenLM/qwen-code/blob/5f412d2e1db7b47c2f5bb5c796366aadac4bea30/packages/core/src/tools/mcp-client.test.ts#L909-L1072) · [Try three cases in Chinese](https://dvd233.github.io/read/#agent)

**Which branch can the agent safely delete?** A `post-checkout` hook can commit and then fail. I changed [Qwen Code](https://github.com/QwenLM/qwen-code/pull/11300) to keep the new branch if its tip moved. [Rollback test](https://github.com/QwenLM/qwen-code/blob/d670d47efe3d7af65ccf152ce2954782edfbbf6c/packages/core/src/utils/git-branches.test.ts#L652-L676) · [Comparison of 21 cases, generated with Claude Code](https://github.com/QwenLM/qwen-code/pull/11300#issuecomment-5589705907)

**What if trace export fails?** In [Alibaba LoongSuite JS](https://github.com/alibaba/loongsuite-js/pull/66), a failed export could interrupt the `agent_end` handler. I used Codex to catch and log the error so trace cleanup can finish. [Immediate and deferred export tests](https://github.com/alibaba/loongsuite-js/blob/355f72bd634d6be2449a5168409020ec2a4eb91c/opentelemetry-instrumentation-openclaw/test/agent-end-stale-close.test.ts#L199-L283)

### Merged fixes and regression tests

<p align="center">
  <a href="https://github.com/agentic-ai-java/argi/pull/114"><picture>
    <source media="(min-width: 1280px) and (prefers-reduced-motion: reduce)" srcset="assets/case-argi.svg" width="408" height="208">
    <source media="(min-width: 1280px)" srcset="assets/case-argi.svg#motion" width="408" height="208">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 670px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 1079px)" width="420" srcset="assets/case-argi.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/case-argi.svg">
    <source media="(max-width: 670px), (min-width: 768px) and (max-width: 1079px)" width="420" srcset="assets/case-argi.svg#motion">
    <img src="assets/case-argi.svg#motion" width="49%" alt="ARGI, merged PR #114. After a JSON round trip, the Java store sorts the Integer 1 before the Long 2147483648 in ascending order."></picture></a>
  <a href="https://github.com/QwenLM/qwen-code/pull/11300"><picture>
    <source media="(min-width: 1280px) and (prefers-reduced-motion: reduce)" srcset="assets/case-qwen.svg" width="408" height="208">
    <source media="(min-width: 1280px)" srcset="assets/case-qwen.svg#motion" width="408" height="208">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 670px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 1079px)" width="420" srcset="assets/case-qwen.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/case-qwen.svg">
    <source media="(max-width: 670px), (min-width: 768px) and (max-width: 1079px)" width="420" srcset="assets/case-qwen.svg#motion">
    <img src="assets/case-qwen.svg#motion" width="49%" alt="Qwen Code, merged PR #11300. If a checkout hook fails, rollback keeps the new branch when its tip has moved and removes it when the tip is unchanged."></picture></a>
  <a href="https://github.com/Tencent/WeKnora/pull/3228"><picture>
    <source media="(min-width: 1280px) and (prefers-reduced-motion: reduce)" srcset="assets/case-weknora.svg" width="408" height="208">
    <source media="(min-width: 1280px)" srcset="assets/case-weknora.svg#motion" width="408" height="208">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 670px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 1079px)" width="420" srcset="assets/case-weknora.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/case-weknora.svg">
    <source media="(max-width: 670px), (min-width: 768px) and (max-width: 1079px)" width="420" srcset="assets/case-weknora.svg#motion">
    <img src="assets/case-weknora.svg#motion" width="49%" alt="WeKnora, merged PR #3228. PDF extraction keeps all four rows under Quantity, with values 124, 237, 68 and 91."></picture></a>
  <a href="https://github.com/ant-design/x/pull/2066"><picture>
    <source media="(min-width: 1280px) and (prefers-reduced-motion: reduce)" srcset="assets/case-request.svg" width="408" height="208">
    <source media="(min-width: 1280px)" srcset="assets/case-request.svg#motion" width="408" height="208">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 670px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 1079px)" width="420" srcset="assets/case-request.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/case-request.svg">
    <source media="(max-width: 670px), (min-width: 768px) and (max-width: 1079px)" width="420" srcset="assets/case-request.svg#motion">
    <img src="assets/case-request.svg#motion" width="49%" alt="Ant Design X, merged PR #2066. A JSON error ends the current request. If request B has already started, an error from A leaves B active."></picture></a>
</p>

- **[ARGI](https://github.com/agentic-ai-java/argi/pull/114)** could throw `ClassCastException` when JSON decoding produced both `Integer` and `Long` values. With AI assistance, I switched to exact `BigInteger` comparisons. [Sorting tests](https://github.com/agentic-ai-java/argi/blob/317e6ba166d7b28242aea78ba8cd88758bbf8103/argi-graph-core/src/test/java/io/github/agentic/ai/graph/store/stores/BaseStoreIntegralSortingTest.java#L66-L95)
- **[WeKnora](https://github.com/Tencent/WeKnora/pull/3228)** removed four rows from a PDF table. My AI-assisted fix uses the column layout to distinguish quantities from page numbers. [PDF tests](https://github.com/Tencent/WeKnora/blob/735eeb1f2db4a9fe7fec34aa0a961cbcc8da9f71/docreader/tests/test_pdf_router.py#L638-L648)
- **[Ant Design X](https://github.com/ant-design/x/pull/2066)** could leave a failed request spinning. I checked the request signal so an error ends its own loading state without interrupting a newer request. [Overlap test](https://github.com/ant-design/x/blob/9077193f1a492ad060d847fd2dbd16061c90f546/packages/x-sdk/src/x-request/__test__/json-state.test.ts#L123-L151) · [Follow-up](https://github.com/ant-design/x/pull/2066#issuecomment-6191215436)

[29 selected projects](#user-content-selected-projects) · [Open proposals](#user-content-open-pull-requests)

## Tech stack

In a **Java service**, I grouped related writes in a single MySQL transaction. In a separate rewards service, I reserved stock in Redis and made the RocketMQ consumer idempotent so a retry could not issue a second reward.

I built a **React Flow editor** that validates connections before a run. A NestJS service schedules the nodes and streams progress back to the editor over SSE.

<p align="center">
  <picture>
    <source media="(min-width: 1280px) and (prefers-reduced-motion: reduce)" srcset="assets/tech-stack.svg" width="846" height="290">
    <source media="(min-width: 1280px)" srcset="assets/tech-stack.svg#motion" width="846" height="290">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 532px), (prefers-reduced-motion: reduce) and (min-width: 768px) and (max-width: 820px)" srcset="assets/tech-stack-compact.svg">
    <source media="(prefers-reduced-motion: reduce) and (min-width: 533px) and (max-width: 752px), (prefers-reduced-motion: reduce) and (min-width: 821px) and (max-width: 1104px)" srcset="assets/tech-stack-medium.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/tech-stack.svg">
    <source media="(max-width: 532px), (min-width: 768px) and (max-width: 820px)" srcset="assets/tech-stack-compact.svg#motion">
    <source media="(min-width: 533px) and (max-width: 752px), (min-width: 821px) and (max-width: 1104px)" srcset="assets/tech-stack-medium.svg#motion">
    <img src="assets/tech-stack.svg#motion" width="100%" alt="Java services. Java · MySQL · Redis · RocketMQ. Caffeine · Prometheus · Grafana. Workflow editors. React · TypeScript · React Flow. Zustand · SSE · Virtualized lists. Agent runtime. Node.js · NestJS · MCP. PostgreSQL · pgvector · Hybrid RAG. Imaging. Python · PyTorch. Camera capture · Spectral reconstruction.">
  </picture>
</p>

In two [FlowGram demos](https://github.com/bytedance/flowgram.ai/pull/1223), pasted nodes could share an ID, turning a connection into a self-loop. I fixed the paste logic to reserve each ID as it was assigned. The [upstream review](https://github.com/bytedance/flowgram.ai/pull/1223#pullrequestreview-5486303999) reports six passing tests per demo.

<details>
<summary>Coding agents and integrations</summary>

<p align="center">
  <a href="https://github.com/MoonshotAI/kimi-cli" title="Kimi Code"><picture><source media="(max-width: 388px)" srcset="assets/tool-kimi.svg" width="114" height="42"><img src="assets/tool-kimi.svg" alt="Kimi Code"></picture></a>
  <a href="https://github.com/openai/codex" title="Codex"><picture><source media="(max-width: 388px)" srcset="assets/tool-codex.svg" width="114" height="42"><img src="assets/tool-codex.svg" alt="Codex"></picture></a>
  <a href="https://pi.dev/" title="Pi"><picture><source media="(max-width: 388px)" srcset="assets/tool-pi.svg" width="114" height="42"><img src="assets/tool-pi.svg" alt="Pi"></picture></a>
  <a href="https://github.com/anthropics/claude-code" title="Claude Code"><picture><source media="(max-width: 388px)" srcset="assets/tool-claude.svg" width="114" height="42"><img src="assets/tool-claude.svg" alt="Claude Code"></picture></a><br>
  <a href="https://github.com/NousResearch/hermes-agent" title="Hermes"><picture><source media="(max-width: 388px)" srcset="assets/tool-hermes.svg" width="114" height="42"><img src="assets/tool-hermes.svg" alt="Hermes"></picture></a>
  <a href="https://github.com/anomalyco/opencode" title="OpenCode"><picture><source media="(max-width: 388px)" srcset="assets/tool-opencode.svg" width="114" height="42"><img src="assets/tool-opencode.svg" alt="OpenCode"></picture></a>
  <a href="https://github.com/zai-org/zcode-plugins" title="ZCode"><picture><source media="(max-width: 388px)" srcset="assets/tool-zcode.svg" width="114" height="42"><img src="assets/tool-zcode.svg" alt="ZCode"></picture></a>
  <a href="https://github.com/deepseek-ai/deepseek-harness" title="DeepSeek Harness"><picture><source media="(max-width: 388px)" srcset="assets/tool-deepseek-harness.svg" width="114" height="42"><img src="assets/tool-deepseek-harness.svg" alt="DeepSeek Harness"></picture></a>
</p>

<a id="drop-the-act"></a>I’m testing how Codex responds to corrections in [Drop the Act](https://github.com/dvd233/drop-the-act), a work in progress.

</details>

## Open-source contributions

### <a id="selected-projects"></a>Merged contributions

- [Qwen Code](https://github.com/QwenLM/qwen-code/pull/12500) keeps working tools available when a legacy MCP server lacks an optional method.
- [ARGI](https://github.com/agentic-ai-java/argi/pull/114) sorts mixed Java integer types in either direction, even when values exceed `Long.MAX_VALUE`.
- [SuperSonic](https://github.com/tencentmusic/supersonic/pull/2443) saves dictionary backups relative to `hanlp.properties`. If the file is missing, it uses the working directory.

Expand a topic for individual patches, tests and AI assistance disclosures. Stars belong to each upstream project.

<details>
<summary><strong>AI agents and Java services</strong> · Qwen Code, ARGI, SuperSonic, WeKnora</summary>

<p><a href="https://github.com/QwenLM/qwen-code" title="QwenLM/qwen-code"><img src="assets/project/qwenlm--qwen-code.svg" width="173" height="26" align="absmiddle" alt="QwenLM/qwen-code"></a> &nbsp;<a href="https://github.com/QwenLM/qwen-code" title="Upstream stars for QwenLM/qwen-code"><kbd>⭐ <!--stars:QwenLM/qwen-code-->31.6k<!--/stars--></kbd></a><br>
Preserved commits made by a failing <code>post-checkout</code> hook <a href="https://github.com/QwenLM/qwen-code/pull/11300" title="QwenLM/qwen-code#11300"><kbd>#11300</kbd></a>.</p>

<details>
<summary>Rollback test · 7 more PRs</summary>

<p>The checkout hook fails in both tests. Rollback keeps the new branch if the hook committed to it and deletes the branch if its tip stayed unchanged.</p>

<ul>
  <li>Codex implemented and tested the fix that preserves the registration URL during MCP discovery <a href="https://github.com/QwenLM/qwen-code/pull/12205" title="QwenLM/qwen-code#12205"><kbd>#12205</kbd></a>.</li>
  <li>Kept the MCP connection active when a server lacked an optional method <a href="https://github.com/QwenLM/qwen-code/pull/12500" title="QwenLM/qwen-code#12500"><kbd>#12500</kbd></a>.</li>
  <li>Disabled LSP for the ACP configuration used in MCP discovery <a href="https://github.com/QwenLM/qwen-code/pull/12256" title="QwenLM/qwen-code#12256"><kbd>#12256</kbd></a>.</li>
  <li>Separated npm packaging diagnostics from verifier output <a href="https://github.com/QwenLM/qwen-code/pull/12367" title="QwenLM/qwen-code#12367"><kbd>#12367</kbd></a>.</li>
  <li>Documented how to recover the ACP writer after an unexpected shutdown <a href="https://github.com/QwenLM/qwen-code/pull/12268" title="QwenLM/qwen-code#12268"><kbd>#12268</kbd></a>.</li>
  <li>Recognized read-only <code>sed</code> aliases <a href="https://github.com/QwenLM/qwen-code/pull/12221" title="QwenLM/qwen-code#12221"><kbd>#12221</kbd></a> and tested deferred MCP tool calls in the SDK end to end <a href="https://github.com/QwenLM/qwen-code/pull/12365" title="QwenLM/qwen-code#12365"><kbd>#12365</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/agentic-ai-java/argi/pull/114" title="agentic-ai-java/argi#114"><img src="assets/project/agentic-ai-java--argi.svg" width="188" height="26" align="absmiddle" alt="agentic-ai-java/argi#114"></a> &nbsp;<a href="https://github.com/agentic-ai-java/argi" title="Upstream stars for agentic-ai-java/argi"><kbd>⭐ <!--stars:agentic-ai-java/argi-->160<!--/stars--></kbd></a><br>
Compared mixed integer types in the Java store without converting them to floating point. The <a href="https://github.com/agentic-ai-java/argi/blob/317e6ba166d7b28242aea78ba8cd88758bbf8103/argi-graph-core/src/test/java/io/github/agentic/ai/graph/store/stores/BaseStoreIntegralSortingTest.java#L66-L95">regression tests</a> cover both sort directions and values beyond <code>Long.MAX_VALUE</code>. I used AI assistance for the fix and tests.</p>

<p><a href="https://github.com/tencentmusic/supersonic/pull/2443" title="tencentmusic/supersonic#2443"><img src="assets/project/tencentmusic--supersonic.svg" width="234" height="26" align="absmiddle" alt="tencentmusic/supersonic#2443"></a> &nbsp;<a href="https://github.com/tencentmusic/supersonic" title="Upstream stars for tencentmusic/supersonic"><kbd>⭐ <!--stars:tencentmusic/supersonic-->5.2k<!--/stars--></kbd></a><br>
Fixed the default backup path in <code>LocalFileConfig</code>. With the properties file in <code>conf</code>, backups now go to <code>conf/data/dictionary/backup</code>. <a href="https://github.com/tencentmusic/supersonic/blob/e3928d095035ef881c6bb0f0d5e39c5843e16de8/headless/chat/src/test/java/com/tencent/supersonic/headless/chat/knowledge/file/LocalFileConfigTest.java#L17-L43">Path tests</a> cover both cases.</p>

<p><a href="https://github.com/Tencent/WeKnora" title="Tencent/WeKnora"><img src="assets/project/tencent--weknora.svg" width="150" height="26" align="absmiddle" alt="Tencent/WeKnora"></a> &nbsp;<a href="https://github.com/Tencent/WeKnora" title="Upstream stars for Tencent/WeKnora"><kbd>⭐ <!--stars:Tencent/WeKnora-->40.1k<!--/stars--></kbd></a><br>
Kept all four values in a PDF quantity column during text extraction <a href="https://github.com/Tencent/WeKnora/pull/3228" title="Tencent/WeKnora#3228"><kbd>#3228</kbd></a>.</p>

<details>
<summary>PDF cleanup test · 5 more PRs</summary>

<p>The test verifies that <code>124</code>, <code>237</code>, <code>68</code> and <code>91</code> remain in separate rows under <code>Quantity</code>.</p>

<ul>
  <li>Exposed structured wiki output in MCP results <a href="https://github.com/Tencent/WeKnora/pull/3590" title="Tencent/WeKnora#3590"><kbd>#3590</kbd></a>.</li>
  <li>Propagated host-project lookup errors to the caller <a href="https://github.com/Tencent/WeKnora/pull/3611" title="Tencent/WeKnora#3611"><kbd>#3611</kbd></a>.</li>
  <li>Coding agents prepared and reviewed two CLI fixes that report interrupted reads during pagination <a href="https://github.com/Tencent/WeKnora/pull/3983" title="Tencent/WeKnora#3983"><kbd>#3983</kbd></a> and restore paginated results in text mode <a href="https://github.com/Tencent/WeKnora/pull/3984" title="Tencent/WeKnora#3984"><kbd>#3984</kbd></a>.</li>
  <li>Kept the caret in place when outdenting Markdown lists <a href="https://github.com/Tencent/WeKnora/pull/4071" title="Tencent/WeKnora#4071"><kbd>#4071</kbd></a>.</li>
</ul>

</details>

</details>

<details>
<summary><strong>Developer tools and agent memory</strong> · open-code-review, AgentScope, TeamAI CLI, OpenViking</summary>

<p><a href="https://github.com/alibaba/open-code-review" title="alibaba/open-code-review"><img src="assets/project/alibaba--open-code-review.svg" width="213" height="26" align="absmiddle" alt="alibaba/open-code-review"></a> &nbsp;<a href="https://github.com/alibaba/open-code-review" title="Upstream stars for alibaba/open-code-review"><kbd>⭐ <!--stars:alibaba/open-code-review-->61.5k<!--/stars--></kbd></a><br>
Wrote each report to a temporary file in the same directory, then replaced the old report atomically <a href="https://github.com/alibaba/open-code-review/pull/1160" title="alibaba/open-code-review#1160"><kbd>#1160</kbd></a>.</p>

<details>
<summary>4 more PRs · configuration, templates and viewer</summary>

<ul>
  <li>Preserved unknown provider and MCP fields during configuration updates <a href="https://github.com/alibaba/open-code-review/pull/1508" title="alibaba/open-code-review#1508"><kbd>#1508</kbd></a>.</li>
  <li>Added Pug <a href="https://github.com/alibaba/open-code-review/pull/1114" title="alibaba/open-code-review#1114"><kbd>#1114</kbd></a> and Jinja <a href="https://github.com/alibaba/open-code-review/pull/1056" title="alibaba/open-code-review#1056"><kbd>#1056</kbd></a> template support.</li>
  <li>Wrapped long session metadata on mobile <a href="https://github.com/alibaba/open-code-review/pull/1458" title="alibaba/open-code-review#1458"><kbd>#1458</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/agentscope-ai/agentscope" title="agentscope-ai/agentscope"><img src="assets/project/agentscope-ai--agentscope.svg" width="207" height="26" align="absmiddle" alt="agentscope-ai/agentscope"></a> &nbsp;<a href="https://github.com/agentscope-ai/agentscope" title="Upstream stars for agentscope-ai/agentscope"><kbd>⭐ <!--stars:agentscope-ai/agentscope-->38.0k<!--/stars--></kbd></a><br>
Grouped streamed Base64 chunks by block ID so replay restores each resource in full <a href="https://github.com/agentscope-ai/agentscope/pull/2551" title="agentscope-ai/agentscope#2551"><kbd>#2551</kbd></a>.</p>

<details>
<summary>1 more PR · Windows example server</summary>

<ul>
  <li>Restored subprocess execution in the Windows example server by disabling hot reload <a href="https://github.com/agentscope-ai/agentscope/pull/2434" title="agentscope-ai/agentscope#2434"><kbd>#2434</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/Tencent/teamai-cli" title="Tencent/teamai-cli"><img src="assets/project/tencent--teamai-cli.svg" width="155" height="26" align="absmiddle" alt="Tencent/teamai-cli"></a> &nbsp;<a href="https://github.com/Tencent/teamai-cli" title="Upstream stars for Tencent/teamai-cli"><kbd>⭐ <!--stars:Tencent/teamai-cli-->6.1k<!--/stars--></kbd></a><br>
Added <code>push --branch</code> and stopped the push if refreshing the team repository would discard local edits <a href="https://github.com/Tencent/teamai-cli/pull/690" title="Tencent/teamai-cli#690"><kbd>#690</kbd></a>.</p>

<details>
<summary>8 more PRs · sync and agent hooks</summary>

<ul>
  <li>Kept configuration changes on the branch selected for a push <a href="https://github.com/Tencent/teamai-cli/pull/820" title="Tencent/teamai-cli#820"><kbd>#820</kbd></a>.</li>
  <li>Added opt-in DeepSeek Harness hooks that preserve unrelated entries and remove the generated bridge on uninstall <a href="https://github.com/Tencent/teamai-cli/pull/689" title="Tencent/teamai-cli#689"><kbd>#689</kbd></a>.</li>
  <li>Propagated file deletions during a push <a href="https://github.com/Tencent/teamai-cli/pull/651" title="Tencent/teamai-cli#651"><kbd>#651</kbd></a> and preserved namespaced rule destinations <a href="https://github.com/Tencent/teamai-cli/pull/654" title="Tencent/teamai-cli#654"><kbd>#654</kbd></a>.</li>
  <li>Pulled shared root instructions <a href="https://github.com/Tencent/teamai-cli/pull/653" title="Tencent/teamai-cli#653"><kbd>#653</kbd></a> and anchored project-relative documentation paths <a href="https://github.com/Tencent/teamai-cli/pull/652" title="Tencent/teamai-cli#652"><kbd>#652</kbd></a>.</li>
  <li>Cleaned up OpenCode hook listeners <a href="https://github.com/Tencent/teamai-cli/pull/688" title="Tencent/teamai-cli#688"><kbd>#688</kbd></a> and preserved additional roles selected during initialization <a href="https://github.com/Tencent/teamai-cli/pull/765" title="Tencent/teamai-cli#765"><kbd>#765</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/volcengine/OpenViking" title="volcengine/OpenViking"><img src="assets/project/volcengine--openviking.svg" width="189" height="26" align="absmiddle" alt="volcengine/OpenViking"></a> &nbsp;<a href="https://github.com/volcengine/OpenViking" title="Upstream stars for volcengine/OpenViking"><kbd>⭐ <!--stars:volcengine/OpenViking-->44.1k<!--/stars--></kbd></a><br>
AI agents generated this entire patch. It restored memory injection in DeepSeek Harness and kept older session tags readable <a href="https://github.com/volcengine/OpenViking/pull/5318" title="volcengine/OpenViking#5318"><kbd>#5318</kbd></a>.</p>

<details>
<summary>Memory replay diagram and two more AI-generated PRs</summary>

<p align="center">
  <a href="https://github.com/volcengine/OpenViking/pull/5318"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/case-openviking.svg">
    <img src="assets/case-openviking.svg#motion" width="420" alt="OpenViking #5318. New writes use plugin:openviking-memory and old sessions still replay. Fully AI-generated PR.">
  </picture></a>
</p>

<ul>
  <li>Kept broad MCP recall queries from being narrowed to the process workspace <a href="https://github.com/volcengine/OpenViking/pull/5346" title="volcengine/OpenViking#5346"><kbd>#5346</kbd></a>.</li>
  <li>Excluded captured message parts from OpenCode plugin state snapshots <a href="https://github.com/volcengine/OpenViking/pull/5179" title="volcengine/OpenViking#5179"><kbd>#5179</kbd></a>.</li>
</ul>

</details>

</details>

<details>
<summary><strong>AI interfaces and editors</strong> · Ant Design X, Taro, FlowGram, OpenAI4S, Grafana, MUI, CopilotKit</summary>

<p><a href="https://github.com/ant-design/x/pull/2066" title="ant-design/x#2066"><img src="assets/project/ant-design--x.svg" width="150" height="26" align="absmiddle" alt="ant-design/x#2066"></a> &nbsp;<a href="https://github.com/ant-design/x" title="Upstream stars for ant-design/x"><kbd>⭐ <!--stars:ant-design/x-->4.9k<!--/stars--></kbd></a><br>
Fixed a stuck loading indicator after a JSON business error. The fix checks which request failed before clearing the loading state.</p>

<p><a href="https://github.com/NervJS/taro" title="NervJS/taro"><img src="assets/project/nervjs--taro.svg" width="107" height="26" align="absmiddle" alt="NervJS/taro"></a> &nbsp;<a href="https://github.com/NervJS/taro" title="Upstream stars for NervJS/taro"><kbd>⭐ <!--stars:NervJS/taro-->37.8k<!--/stars--></kbd></a><br>
Restored a separate stylesheet for each mini-program page when Vite combined identical CSS <a href="https://github.com/NervJS/taro/pull/19492" title="NervJS/taro#19492"><kbd>#19492</kbd></a>.</p>

<details>
<summary>7 more PRs · components, mini-programs and React Native</summary>

<ul>
  <li>Centered <code>aspectFit</code> images horizontally <a href="https://github.com/NervJS/taro/pull/19491" title="NervJS/taro#19491"><kbd>#19491</kbd></a>.</li>
  <li>Supported the phone-number quota toast on WeChat <a href="https://github.com/NervJS/taro/pull/19493" title="NervJS/taro#19493"><kbd>#19493</kbd></a> and the hold-keyboard input prop on Swan <a href="https://github.com/NervJS/taro/pull/19494" title="NervJS/taro#19494"><kbd>#19494</kbd></a>.</li>
  <li>Fixed request declarations <a href="https://github.com/NervJS/taro/pull/19495" title="NervJS/taro#19495"><kbd>#19495</kbd></a> and added <code>requestCommonPayment</code> typings <a href="https://github.com/NervJS/taro/pull/19496" title="NervJS/taro#19496"><kbd>#19496</kbd></a>.</li>
  <li>Preserved real upload filenames in React Native <a href="https://github.com/NervJS/taro/pull/19507" title="NervJS/taro#19507"><kbd>#19507</kbd></a> and installed the missing Babel preset <a href="https://github.com/NervJS/taro/pull/19521" title="NervJS/taro#19521"><kbd>#19521</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/bytedance/flowgram.ai/pull/1223" title="bytedance/flowgram.ai#1223"><img src="assets/project/bytedance--flowgram-ai.svg" width="219" height="26" align="absmiddle" alt="bytedance/flowgram.ai#1223"></a> &nbsp;<a href="https://github.com/bytedance/flowgram.ai" title="Upstream stars for bytedance/flowgram.ai"><kbd>⭐ <!--stars:bytedance/flowgram.ai-->8.7k<!--/stars--></kbd></a><br>
In both editor demos, I reserved clipboard IDs and new IDs during paste so a connection between two nodes couldn’t become a self-loop. <a href="https://github.com/bytedance/flowgram.ai/blob/2ee4a9d2aaf11850276b7d72eeb0ad5bed0e2948/apps/demo-free-layout/src/shortcuts/paste/unique-workflow.test.ts#L30-L46">Paste test</a></p>

<p align="center">
  <a href="https://github.com/bytedance/flowgram.ai/pull/1223"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/case-flowgram.svg">
    <img src="assets/case-flowgram.svg#motion" width="420" alt="ByteDance FlowGram, merged PR #1223. Reserving IDs during paste keeps two nodes distinct, so their edge no longer loops back to the same node."></picture></a>
</p>

<p><a href="https://github.com/PKU-YuanGroup/OpenAI4S/pull/216" title="PKU-YuanGroup/OpenAI4S#216"><img src="assets/project/pku-yuangroup--openai4s.svg" width="240" height="26" align="absmiddle" alt="PKU-YuanGroup/OpenAI4S#216"></a> &nbsp;<a href="https://github.com/PKU-YuanGroup/OpenAI4S" title="Upstream stars for PKU-YuanGroup/OpenAI4S"><kbd>⭐ <!--stars:PKU-YuanGroup/OpenAI4S-->691<!--/stars--></kbd></a><br>
An AI-assisted fix tracks requests per frame so late execution history cannot overwrite newer cells. The PR includes 17 unit tests and a browser test that reverses the response order.</p>

<p><a href="https://github.com/grafana/grafana-pathfinder-app" title="grafana/grafana-pathfinder-app"><img src="assets/project/grafana--grafana-pathfinder-app.svg" width="254" height="26" align="absmiddle" alt="grafana/grafana-pathfinder-app"></a> &nbsp;<a href="https://github.com/grafana/grafana-pathfinder-app" title="Upstream stars for grafana/grafana-pathfinder-app"><kbd>⭐ <!--stars:grafana/grafana-pathfinder-app-->25<!--/stars--></kbd></a><br>
Made bulk deletion a single undoable edit, even when the selection spans root blocks, nested sections and conditional branches <a href="https://github.com/grafana/grafana-pathfinder-app/pull/1890" title="grafana/grafana-pathfinder-app#1890"><kbd>#1890</kbd></a>.</p>

<details>
<summary>Bulk deletion and undo · 31 merged PRs in this project</summary>

<ul>
  <li>Users can select blocks at the root, in nested sections and in conditional branches. The editor asks for confirmation and deletes the selected blocks in one undoable edit.</li>
  <li>The other changes cover the coda VM lifecycle, documentation retrieval, linting and end-to-end tests.</li>
</ul>

</details>

<p><a href="https://github.com/mui/material-ui/pull/49318" title="mui/material-ui#49318"><img src="assets/project/mui--material-ui.svg" width="185" height="26" align="absmiddle" alt="mui/material-ui#49318"></a> &nbsp;<a href="https://github.com/mui/material-ui" title="Upstream stars for mui/material-ui"><kbd>⭐ <!--stars:mui/material-ui-->99.6k<!--/stars--></kbd></a><br>
Restored inline completion for highlighted options without changing typed text, selection or <code>freeSolo</code> behavior.</p>

<p><a href="https://github.com/CopilotKit/CopilotKit/pull/7761" title="CopilotKit/CopilotKit#7761"><img src="assets/project/copilotkit--copilotkit.svg" width="209" height="26" align="absmiddle" alt="CopilotKit/CopilotKit#7761"></a> &nbsp;<a href="https://github.com/CopilotKit/CopilotKit" title="Upstream stars for CopilotKit/CopilotKit"><kbd>⭐ <!--stars:CopilotKit/CopilotKit-->39.4k<!--/stars--></kbd></a><br>
Added isolated CI tests for Strands tools that check session boundaries, state and history restoration, and generated IDs.</p>

</details>

<details>
<summary><strong>Components and builds</strong> · Rsdoctor, ahooks, Ant Design CLI, TDesign Vue and React, Wujie, Semi Design</summary>

<p><a href="https://github.com/web-infra-dev/rsdoctor" title="web-infra-dev/rsdoctor"><img src="assets/project/web-infra-dev--rsdoctor.svg" width="183" height="26" align="absmiddle" alt="web-infra-dev/rsdoctor"></a> &nbsp;<a href="https://github.com/web-infra-dev/rsdoctor" title="Upstream stars for web-infra-dev/rsdoctor"><kbd>⭐ <!--stars:web-infra-dev/rsdoctor-->1.2k<!--/stars--></kbd></a><br>
Fixed a Windows bug that made the bundle analyzer report zero for module sizes <a href="https://github.com/web-infra-dev/rsdoctor/pull/2102" title="web-infra-dev/rsdoctor#2102"><kbd>#2102</kbd></a>.</p>

<details>
<summary>2 more PRs · bundle analysis</summary>

<ul>
  <li>Applied the selected units to bundle-size filters <a href="https://github.com/web-infra-dev/rsdoctor/pull/2075" title="web-infra-dev/rsdoctor#2075"><kbd>#2075</kbd></a>.</li>
  <li>Made module trees sortable by bundled size or source size <a href="https://github.com/web-infra-dev/rsdoctor/pull/2101" title="web-infra-dev/rsdoctor#2101"><kbd>#2101</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/alibaba/hooks" title="alibaba/hooks"><img src="assets/project/alibaba--hooks.svg" width="124" height="26" align="absmiddle" alt="alibaba/hooks"></a> &nbsp;<a href="https://github.com/alibaba/hooks" title="Upstream stars for alibaba/hooks"><kbd>⭐ <!--stars:alibaba/hooks-->15.0k<!--/stars--></kbd></a><br>
Reset <code>loadingMore</code> on cancellation so infinite scrolling could resume <a href="https://github.com/alibaba/hooks/pull/2970" title="alibaba/hooks#2970"><kbd>#2970</kbd></a>.</p>

<details>
<summary>2 more PRs · types and storage</summary>

<ul>
  <li>Kept <code>useLatest</code> and <code>useUnmountedRef</code> mutable and non-nullable after the React 19 type upgrade. Added a test for the generated declarations <a href="https://github.com/alibaba/hooks/pull/2956" title="alibaba/hooks#2956"><kbd>#2956</kbd></a>.</li>
  <li>Clarified the synchronization scope of session storage <a href="https://github.com/alibaba/hooks/pull/2972" title="alibaba/hooks#2972"><kbd>#2972</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/ant-design/ant-design-cli/pull/241" title="ant-design/ant-design-cli#241"><img src="assets/project/ant-design--ant-design-cli.svg" width="233" height="26" align="absmiddle" alt="ant-design/ant-design-cli#241"></a> &nbsp;<a href="https://github.com/ant-design/ant-design-cli" title="Upstream stars for ant-design/ant-design-cli"><kbd>⭐ <!--stars:ant-design/ant-design-cli-->279<!--/stars--></kbd></a><br>
Updated <code>antd usage</code> and <code>antd lint</code> to parse JSX in <code>.js</code> files while still reporting syntax errors.</p>

<p><a href="https://github.com/Tencent/tdesign-vue-next" title="Tencent/tdesign-vue-next"><img src="assets/project/tencent--tdesign-vue-next.svg" width="208" height="26" align="absmiddle" alt="Tencent/tdesign-vue-next"></a> &nbsp;<a href="https://github.com/Tencent/tdesign-vue-next" title="Upstream stars for Tencent/tdesign-vue-next"><kbd>⭐ <!--stars:Tencent/tdesign-vue-next-->2.2k<!--/stars--></kbd></a><br>
Kept TreeSelect values in sync when users removed tags in all-value mode <a href="https://github.com/Tencent/tdesign-vue-next/pull/6998" title="Tencent/tdesign-vue-next#6998"><kbd>#6998</kbd></a>.</p>

<details>
<summary>3 more PRs · component behavior</summary>

<ul>
  <li>Restored the Dropdown <code>onClick</code> option type <a href="https://github.com/Tencent/tdesign-vue-next/pull/6959" title="Tencent/tdesign-vue-next#6959"><kbd>#6959</kbd></a>.</li>
  <li>Handled functional submenu parents in Menu <a href="https://github.com/Tencent/tdesign-vue-next/pull/6967" title="Tencent/tdesign-vue-next#6967"><kbd>#6967</kbd></a>.</li>
  <li>Restored retained InputNumber values after clearing and blurring the input <a href="https://github.com/Tencent/tdesign-vue-next/pull/6995" title="Tencent/tdesign-vue-next#6995"><kbd>#6995</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/Tencent/tdesign-react/pull/4425" title="Tencent/tdesign-react#4425"><img src="assets/project/tencent--tdesign-react.svg" width="219" height="26" align="absmiddle" alt="Tencent/tdesign-react#4425"></a> &nbsp;<a href="https://github.com/Tencent/tdesign-react" title="Upstream stars for Tencent/tdesign-react"><kbd>⭐ <!--stars:Tencent/tdesign-react-->994<!--/stars--></kbd></a><br>
Restored both handles on an empty range slider while preserving scalar callbacks for numeric inputs. Added 28 regression tests covering dragging, controlled values and callbacks.</p>

<p><a href="https://github.com/Tencent/wujie" title="Tencent/wujie"><img src="assets/project/tencent--wujie.svg" width="122" height="26" align="absmiddle" alt="Tencent/wujie"></a> &nbsp;<a href="https://github.com/Tencent/wujie" title="Upstream stars for Tencent/wujie"><kbd>⭐ <!--stars:Tencent/wujie-->5.1k<!--/stars--></kbd></a><br>
Exposed <code>clearAssetsCache</code> in the React, Vue 2 and Vue 3 wrappers <a href="https://github.com/Tencent/wujie/pull/1113" title="Tencent/wujie#1113"><kbd>#1113</kbd></a>.</p>

<details>
<summary>1 more PR · Vue 2 wrapper</summary>

<ul>
  <li>Allowed parent styles to apply without a registration warning by removing the reserved <code>style</code> prop declaration <a href="https://github.com/Tencent/wujie/pull/1105" title="Tencent/wujie#1105"><kbd>#1105</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/DouyinFE/semi-design/pull/3352" title="DouyinFE/semi-design#3352"><img src="assets/project/douyinfe--semi-design.svg" width="222" height="26" align="absmiddle" alt="DouyinFE/semi-design#3352"></a> &nbsp;<a href="https://github.com/DouyinFE/semi-design" title="Upstream stars for DouyinFE/semi-design"><kbd>⭐ <!--stars:DouyinFE/semi-design-->10.9k<!--/stars--></kbd></a><br>
Made Escape close only the topmost modal. In <a href="https://github.com/DouyinFE/semi-design/pull/3370" title="DouyinFE/semi-design#3370"><kbd>#3370</kbd></a>, I fixed <code>AIChatInput</code> so a message can start with a blank line. The <a href="https://github.com/DouyinFE/semi-design/blob/9f36d70eb0ab8788767b687a8cae1aed58a5026c/packages/semi-ui/aiChatInput/__test__/aiChatInputFoundation.test.js#L20-L45">regression tests</a> cover both leading blank lines and an entirely empty message.</p>

</details>

<details>
<summary><strong>Visualization and packages</strong> · amis, G6, Cherry Markdown, pnpm, Chakra UI, Ant Design</summary>

<p><a href="https://github.com/baidu/amis/pull/21529" title="baidu/amis#21529"><img src="assets/project/baidu--amis.svg" width="154" height="26" align="absmiddle" alt="baidu/amis#21529"></a> &nbsp;<a href="https://github.com/baidu/amis" title="Upstream stars for baidu/amis"><kbd>⭐ <!--stars:baidu/amis-->18.9k<!--/stars--></kbd></a><br>
Fixed a mobile <code>CityArea</code> crash when a saved county has no district level. Added 18 component tests for restoring, choosing and confirming values.</p>

<p><a href="https://github.com/antvis/G6/pull/7682" title="antvis/G6#7682"><img src="assets/project/antvis--g6.svg" width="146" height="26" align="absmiddle" alt="antvis/G6#7682"></a> &nbsp;<a href="https://github.com/antvis/G6" title="Upstream stars for antvis/G6"><kbd>⭐ <!--stars:antvis/G6-->12.4k<!--/stars--></kbd></a><br>
Kept the initial full scan, then limited label collision checks to the visible area after zooming or redrawing. Added a zoom regression test.</p>

<p><a href="https://github.com/Tencent/cherry-markdown" title="Tencent/cherry-markdown"><img src="assets/project/tencent--cherry-markdown.svg" width="213" height="26" align="absmiddle" alt="Tencent/cherry-markdown"></a> &nbsp;<a href="https://github.com/Tencent/cherry-markdown" title="Upstream stars for Tencent/cherry-markdown"><kbd>⭐ <!--stars:Tencent/cherry-markdown-->5.0k<!--/stars--></kbd></a><br>
Prevented late image callbacks from updating a destroyed previewer <a href="https://github.com/Tencent/cherry-markdown/pull/1871" title="Tencent/cherry-markdown#1871"><kbd>#1871</kbd></a>.</p>

<details>
<summary>1 more PR · toolbar layout</summary>

<ul>
  <li>Centered toolbar menu icons and text across font sizes and wrapped labels <a href="https://github.com/Tencent/cherry-markdown/pull/1898" title="Tencent/cherry-markdown#1898"><kbd>#1898</kbd></a>.</li>
</ul>

</details>

<p><a href="https://github.com/pnpm/pnpm/pull/14708" title="pnpm/pnpm#14708"><img src="assets/project/pnpm--pnpm.svg" width="161" height="26" align="absmiddle" alt="pnpm/pnpm#14708"></a> &nbsp;<a href="https://github.com/pnpm/pnpm" title="Upstream stars for pnpm/pnpm"><kbd>⭐ <!--stars:pnpm/pnpm-->37.4k<!--/stars--></kbd></a><br>
Omitted empty package authors from software bills of materials. Codex wrote the patch and Claude Code reviewed and revised it.</p>

<p><a href="https://github.com/chakra-ui/chakra-ui/pull/10979" title="chakra-ui/chakra-ui#10979"><img src="assets/project/chakra-ui--chakra-ui.svg" width="207" height="26" align="absmiddle" alt="chakra-ui/chakra-ui#10979"></a> &nbsp;<a href="https://github.com/chakra-ui/chakra-ui" title="Upstream stars for chakra-ui/chakra-ui"><kbd>⭐ <!--stars:chakra-ui/chakra-ui-->40.8k<!--/stars--></kbd></a><br>
Styled the disabled delete button in the file uploader.</p>

<p><a href="https://github.com/ant-design/ant-design/pull/59173" title="ant-design/ant-design#59173"><img src="assets/project/ant-design--ant-design.svg" width="226" height="26" align="absmiddle" alt="ant-design/ant-design#59173"></a> &nbsp;<a href="https://github.com/ant-design/ant-design" title="Upstream stars for ant-design/ant-design"><kbd>⭐ <!--stars:ant-design/ant-design-->100.8k<!--/stars--></kbd></a><br>
Corrected the Chinese contribution guide’s link to the English locale list so contributors can update both lists.</p>

</details>

<details>
<summary><strong>Data and portability</strong> · open-city-ai/haidian</summary>

<p><a href="https://github.com/open-city-ai/haidian" title="open-city-ai/haidian"><img src="assets/project/open-city-ai--haidian.svg" width="164" height="26" align="absmiddle" alt="open-city-ai/haidian"></a> &nbsp;<a href="https://github.com/open-city-ai/haidian" title="Upstream stars for open-city-ai/haidian"><kbd>⭐ <!--stars:open-city-ai/haidian-->418<!--/stars--></kbd></a><br>
Submitted a 41-file bilingual civic data package with source records and reproducible checks <a href="https://github.com/open-city-ai/haidian/pull/2540" title="open-city-ai/haidian#2540"><kbd>#2540</kbd></a>.</p>

<details>
<summary>Package scope and two more fixes</summary>

The repository accepted the package for intake. It contains offline HTML and PDF, GeoJSON, source records and checks. The geometry was provisional. Gallery publication and government endorsement require separate decisions.

- **Windows file locks** <a href="https://github.com/open-city-ai/haidian/pull/3859" title="open-city-ai/haidian#3859"><kbd>open-city-ai/haidian#3859</kbd></a> · An unconditional `fcntl` import blocked test collection on Windows. I added platform-specific locking and the first regression test. A maintainer corrected the production file-open path and strengthened the test. All 21 targeted tests then passed.
- **Review follow-ups** <a href="https://github.com/open-city-ai/haidian/pull/3982" title="open-city-ai/haidian#3982"><kbd>open-city-ai/haidian#3982</kbd></a> · I separated future follow-ups from immediate blockers by recording a trigger and owner. The reviewer still blocks on missing or malformed repairs.

</details>

</details>

<details>
<summary><strong>Contribution map by area</strong></summary>

| Area | Project | Status | Selected work |
|---|---|---|---|
| ☕ **Java backend** | [agentic-ai-java/argi](https://github.com/agentic-ai-java/argi) · [tencentmusic/supersonic](https://github.com/tencentmusic/supersonic) | `2 merged` | Exact integer sorting after JSON deserialization and dictionary backup paths |
| 🎓 **Interactive learning tooling** | [grafana/grafana-pathfinder-app](https://github.com/grafana/grafana-pathfinder-app) | `31 PRs · 31 merged` | Block editor bulk actions, coda VM lifecycle, docs retrieval, Windows check-runner fixes, linting and end-to-end tests |
| 🏙️ **Civic data delivery** | [open-city-ai/haidian](https://github.com/open-city-ai/haidian) | `28 PRs · 27 merged` | Structured submissions, geometry sources, deterministic artifacts, review semantics, and a CJK font screenshot regression |
| 🤖 **AI agent systems** | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) · [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) | `10 merged` | Windows compatibility, streamed tool results, Git rollback and MCP discovery |
| 🧩 **Frontend component ecosystems** | [ant-design/ant-design](https://github.com/ant-design/ant-design) · [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) · [DouyinFE/semi-design](https://github.com/DouyinFE/semi-design) · [alibaba/hooks](https://github.com/alibaba/hooks) · [nuxt/ui](https://github.com/nuxt/ui) · [Tencent/tdesign-vue-next](https://github.com/Tencent/tdesign-vue-next) · [Tencent/cherry-markdown](https://github.com/Tencent/cherry-markdown) · [mui/material-ui](https://github.com/mui/material-ui) · [ant-design/x](https://github.com/ant-design/x) · [radix-ui/primitives](https://github.com/radix-ui/primitives) | `18 merged · 5 open` | [Toast swipes after pointer capture loss](https://github.com/radix-ui/primitives/pull/4142), [threshold tests](https://github.com/radix-ui/primitives/blob/341a1ca2c21e0cc35322f4d3cae8d5d0e80be0b9/packages/react/toast/src/toast.test.tsx#L329-L373), chat input, request state, stacked modals, [React ref types](https://github.com/alibaba/hooks/pull/2956), infinite scrolling and [Nuxt UI examples for coding agents](https://github.com/nuxt/ui/pull/6937) |
| 🔍 **Code review tooling** | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | `6 PRs · 5 merged` | Added Pug and Jinja support, made report writes atomic, preserved unknown configuration fields and wrapped long text on mobile |
| 🔐 **AI safety & evaluation** | [microsoft/PyRIT](https://github.com/microsoft/PyRIT) · [wandb/rai-toolkit](https://github.com/wandb/rai-toolkit) | `2 merged` | Restoring the feedback dialog after confirmation and passing explicit options to adapters |
| 🛠️ **Web & build tooling** | [pnpm/pnpm](https://github.com/pnpm/pnpm) · [crxjs/chrome-extension-tools](https://github.com/crxjs/chrome-extension-tools) · [storybookjs/storybook](https://github.com/storybookjs/storybook) · [parcel-bundler/parcel](https://github.com/parcel-bundler/parcel) · [web-infra-dev/rsdoctor](https://github.com/web-infra-dev/rsdoctor) · [ant-design/ant-design-cli](https://github.com/ant-design/ant-design-cli) | `7 merged · 1 open` | Merged fixes cover JSX, software bills of materials, source maps, bundle sizes and module resolution. A byte order mark parsing fix remains open |
| 💻 **Desktop UX** | [desktop/desktop](https://github.com/desktop/desktop) · [kando-menu/kando](https://github.com/kando-menu/kando) | `1 merged · 1 open` | The WebSocket message action merged. The pull request suggestion fix remains open |
| 🧠 **Agent memory & Node.js** | [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | `2 merged · 3 open` | Auto-Sync documentation and [local timestamps in Knowledge logs](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1272) merged. Open PRs cover proxy settings, SQLite filtering and store initialization |
| 📱 **Cross-platform UI** | [NervJS/taro](https://github.com/NervJS/taro) · [NervJS/taro-docs](https://github.com/NervJS/taro-docs) | `8 merged · 1 open` | Merged fixes cover shared CSS, images, types, Swan input, React Native uploads and Babel. A documentation change remains open |
| 🖥️ **Agent desktop UI** | [bytedance/UI-TARS-desktop](https://github.com/bytedance/UI-TARS-desktop) | `8 open` | Agent server streaming, MCP initialization, device actions, and workspace search ordering |
| 📖 **Knowledge & RAG** | [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | `6 merged · 2 open` | Merged fixes cover MCP results, lookup errors, pagination, caret position and PDF extraction. Open proposals cover spreadsheet previews and SQL uploads |
| 🧭 **Search & coordinates** | [organicmaps/organicmaps](https://github.com/organicmaps/organicmaps) | `1 open` | C++ search behavior for space-separated DMS coordinates |

</details>

### Open pull requests

These proposals were open on 26 December 2026. [See all open upstream PRs](https://github.com/search?q=is%3Apr+is%3Aopen+author%3Advd233+is%3Apublic+-user%3Advd233&type=pullrequests)

<details>
  <summary><strong>Kimi Agent SDK, DeepSeek Recipe and GLM-OCR · 3 open PRs</strong></summary>

- [Kimi Agent SDK #227](https://github.com/MoonshotAI/kimi-agent-sdk/pull/227) · Reject pending Node.js requests when the CLI exits before replying, even on exit code <code>0</code>.
- [DeepSeek Recipe #22](https://github.com/deepseek-ai/deepseek-recipe/pull/22) · Preserve custom tool names so the Responses demo can distinguish custom tools from function calls.
- [GLM-OCR #248](https://github.com/zai-org/GLM-OCR/pull/248) · Report OCR failures without overwriting existing files, while accepting valid empty results.

</details>

<details>
  <summary><strong>AI agents and retrieval · 13 open PRs</strong></summary>

  - [TencentCloud/TencentDB-Agent-Memory#1173](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1173) · Honor <code>recordIds</code> filtering in the SQLite L1 query path.
  - [TencentCloud/TencentDB-Agent-Memory#1172](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1172) · Allow a fresh initialization after a failed attempt or a store closure.
  - [TencentCloud/TencentDB-Agent-Memory#1171](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1171) · Keep Node's global proxy dispatcher intact while loading <code>undici@8</code>.
  - [bytedance/UI-TARS-desktop#1982](https://github.com/bytedance/UI-TARS-desktop/pull/1982) · Reject existing move destinations in the MCP filesystem server.
  - [bytedance/UI-TARS-desktop#1981](https://github.com/bytedance/UI-TARS-desktop/pull/1981) · Allow recursive directory creation in the MCP filesystem server.
  - [bytedance/UI-TARS-desktop#1979](https://github.com/bytedance/UI-TARS-desktop/pull/1979) · Preserve literal edit replacement text in the MCP filesystem server.
  - [bytedance/UI-TARS-desktop#1961](https://github.com/bytedance/UI-TARS-desktop/pull/1961) · Prioritize source workspace results in the contextual selector.
  - [bytedance/UI-TARS-desktop#1960](https://github.com/bytedance/UI-TARS-desktop/pull/1960) · Surface MCP agent initialization failures.
  - [bytedance/UI-TARS-desktop#1959](https://github.com/bytedance/UI-TARS-desktop/pull/1959) · Add default search exclusions to the MCP filesystem server.
  - [bytedance/UI-TARS-desktop#1958](https://github.com/bytedance/UI-TARS-desktop/pull/1958) · Await asynchronous ADB device actions.
  - [bytedance/UI-TARS-desktop#1957](https://github.com/bytedance/UI-TARS-desktop/pull/1957) · Free the agent server’s stream slot if startup fails.
  - [Tencent/WeKnora#3592](https://github.com/Tencent/WeKnora/pull/3592) · Prevent large spreadsheet preview crashes.
  - [Tencent/WeKnora#3499](https://github.com/Tencent/WeKnora/pull/3499) · Accept SQL uploads and route them through MarkItDown.
</details>

<details>
  <summary><strong>Mobile and web interfaces · 4 open PRs</strong></summary>

  - [Tencent/vConsole#739](https://github.com/Tencent/vConsole/pull/739) · Guard reserved request IDs against prototype pollution in the Network panel.
  - [Tencent/vConsole#737](https://github.com/Tencent/vConsole/pull/737) · Restore inherited event properties in log output.
  - [baidu/amis#21525](https://github.com/baidu/amis/pull/21525) · Allow spaces in table quick-edit inputs.
  - [baidu/amis#21517](https://github.com/baidu/amis/pull/21517) · Restore list order on drag reset.
</details>

<details>
  <summary><strong>Frontend platforms and tooling · 5 open PRs</strong></summary>

  - [TanStack/router#8283](https://github.com/TanStack/router/pull/8283) · Reject unsuccessful JSON responses from server functions. An AI agent wrote this proposal and I reviewed it.
  - [adobe/react-spectrum#10629](https://github.com/adobe/react-spectrum/pull/10629) · Use the document viewport for page-scrolling LoadMoreItems.
  - [adobe/react-spectrum#10619](https://github.com/adobe/react-spectrum/pull/10619) · Support disabling entire listboxes.
  - [adobe/react-spectrum#10596](https://github.com/adobe/react-spectrum/pull/10596) · Preserve the active FocusScope when a sibling unmounts.
  - [adobe/react-spectrum#10595](https://github.com/adobe/react-spectrum/pull/10595) · Limit `ariaHideOutside` to the target document.
</details>

### Full footprint

The total counts every public PR I opened outside my own repositories, including those closed without a merge. Stars belong to the upstream projects.

<!--START_SECTION:oss-footprint-->
| Project | ⭐ | PRs | ✅ Merged | 🚀 Open |
|:---|:---:|:---:|:---:|:---:|
| **Total across 162 upstream projects** |  | **403** | **199** | **135** |

<details>
<summary><strong>✅ 77 projects with merged PRs</strong></summary>

| Project | ⭐ | PRs | ✅ Merged | 🚀 Open |
|:---|:---:|:---:|:---:|:---:|
| [`grafana/grafana-pathfinder-app`](https://github.com/grafana/grafana-pathfinder-app) | 25 | 31 | 31 | 0 |
| [`open-city-ai/haidian`](https://github.com/open-city-ai/haidian) | 418 | 28 | 27 | 0 |
| [`Tencent/teamai-cli`](https://github.com/Tencent/teamai-cli) | 6105 | 11 | 9 | 0 |
| [`PKU-YuanGroup/OpenAI4S`](https://github.com/PKU-YuanGroup/OpenAI4S) | 691 | 10 | 9 | 0 |
| [`NervJS/taro`](https://github.com/NervJS/taro) | 37780 | 8 | 8 | 0 |
| [`QwenLM/qwen-code`](https://github.com/QwenLM/qwen-code) | 31593 | 12 | 8 | 0 |
| [`Tencent/WeKnora`](https://github.com/Tencent/WeKnora) | 40056 | 11 | 6 | 2 |
| [`alibaba/open-code-review`](https://github.com/alibaba/open-code-review) | 61498 | 6 | 5 | 0 |
| [`Tencent/tdesign-vue-next`](https://github.com/Tencent/tdesign-vue-next) | 2225 | 5 | 4 | 1 |
| [`michaelegner/architecture-intelligence-platform`](https://github.com/michaelegner/architecture-intelligence-platform) | 9 | 4 | 4 | 0 |
| [`volcengine/OpenViking`](https://github.com/volcengine/OpenViking) | 44113 | 5 | 3 | 1 |
| [`alibaba/hooks`](https://github.com/alibaba/hooks) | 14979 | 4 | 3 | 1 |
| [`web-infra-dev/rsdoctor`](https://github.com/web-infra-dev/rsdoctor) | 1158 | 3 | 3 | 0 |
| [`agentscope-ai/agentscope`](https://github.com/agentscope-ai/agentscope) | 38045 | 3 | 2 | 0 |
| [`TencentCloud/TencentDB-Agent-Memory`](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31690 | 8 | 2 | 3 |
| [`Tencent/omi`](https://github.com/Tencent/omi) | 13291 | 2 | 2 | 0 |
| [`antvis/G2`](https://github.com/antvis/G2) | 12696 | 2 | 2 | 0 |
| [`antvis/G6`](https://github.com/antvis/G6) | 12444 | 3 | 2 | 1 |
| [`wxt-dev/wxt`](https://github.com/wxt-dev/wxt) | 10882 | 3 | 2 | 1 |
| [`DouyinFE/semi-design`](https://github.com/DouyinFE/semi-design) | 10871 | 2 | 2 | 0 |
| [`bytedance/xgplayer`](https://github.com/bytedance/xgplayer) | 9325 | 4 | 2 | 0 |
| [`bytedance/flowgram.ai`](https://github.com/bytedance/flowgram.ai) | 8666 | 4 | 2 | 2 |
| [`nuxt/ui`](https://github.com/nuxt/ui) | 7173 | 2 | 2 | 0 |
| [`Tencent/wujie`](https://github.com/Tencent/wujie) | 5076 | 2 | 2 | 0 |
| [`Tencent/cherry-markdown`](https://github.com/Tencent/cherry-markdown) | 4952 | 2 | 2 | 0 |
| [`snapotter-hq/SnapOtter`](https://github.com/snapotter-hq/SnapOtter) | 3124 | 2 | 2 | 0 |
| [`reticlehq/reticle`](https://github.com/reticlehq/reticle) | 1376 | 2 | 2 | 0 |
| [`Tencent/tdesign-common`](https://github.com/Tencent/tdesign-common) | 198 | 2 | 2 | 0 |
| [`ant-design/ant-design`](https://github.com/ant-design/ant-design) | 100771 | 1 | 1 | 0 |
| [`mui/material-ui`](https://github.com/mui/material-ui) | 99582 | 1 | 1 | 0 |
| [`storybookjs/storybook`](https://github.com/storybookjs/storybook) | 92103 | 4 | 1 | 0 |
| [`cline/cline`](https://github.com/cline/cline) | 72370 | 1 | 1 | 0 |
| [`chakra-ui/chakra-ui`](https://github.com/chakra-ui/chakra-ui) | 40837 | 1 | 1 | 0 |
| [`CopilotKit/CopilotKit`](https://github.com/CopilotKit/CopilotKit) | 39411 | 1 | 1 | 0 |
| [`pnpm/pnpm`](https://github.com/pnpm/pnpm) | 37374 | 2 | 1 | 0 |
| [`mantinedev/mantine`](https://github.com/mantinedev/mantine) | 32153 | 1 | 1 | 0 |
| [`eslint/eslint`](https://github.com/eslint/eslint) | 27816 | 1 | 1 | 0 |
| [`youzan/vant`](https://github.com/youzan/vant) | 24428 | 2 | 1 | 1 |
| [`meta/lexical`](https://github.com/meta/lexical) | 24121 | 2 | 1 | 1 |
| [`camsong/You-Dont-Need-jQuery`](https://github.com/camsong/You-Dont-Need-jQuery) | 20114 | 1 | 1 | 0 |
| [`radix-ui/primitives`](https://github.com/radix-ui/primitives) | 19879 | 2 | 1 | 0 |
| [`eggjs/egg`](https://github.com/eggjs/egg) | 18981 | 1 | 1 | 0 |
| [`baidu/amis`](https://github.com/baidu/amis) | 18890 | 3 | 1 | 2 |
| [`langchain-ai/langchainjs`](https://github.com/langchain-ai/langchainjs) | 18410 | 2 | 1 | 1 |
| [`Tencent/BrowserSkill`](https://github.com/Tencent/BrowserSkill) | 11239 | 1 | 1 | 0 |
| [`gridstack/gridstack.js`](https://github.com/gridstack/gridstack.js) | 9281 | 1 | 1 | 0 |
| [`Tencent/AI-Infra-Guard`](https://github.com/Tencent/AI-Infra-Guard) | 8089 | 1 | 1 | 0 |
| [`dequelabs/axe-core`](https://github.com/dequelabs/axe-core) | 8082 | 1 | 1 | 0 |
| [`antvis/Infographic`](https://github.com/antvis/Infographic) | 7300 | 2 | 1 | 1 |
| [`conorbronsdon/avoid-ai-writing`](https://github.com/conorbronsdon/avoid-ai-writing) | 7066 | 1 | 1 | 0 |
| [`kando-menu/kando`](https://github.com/kando-menu/kando) | 6886 | 1 | 1 | 0 |
| [`callstack/agent-device`](https://github.com/callstack/agent-device) | 5899 | 1 | 1 | 0 |
| [`microsoft/PyRIT`](https://github.com/microsoft/PyRIT) | 5457 | 1 | 1 | 0 |
| [`tencentmusic/supersonic`](https://github.com/tencentmusic/supersonic) | 5243 | 1 | 1 | 0 |
| [`ant-design/x`](https://github.com/ant-design/x) | 4888 | 5 | 1 | 3 |
| [`crxjs/chrome-extension-tools`](https://github.com/crxjs/chrome-extension-tools) | 4191 | 1 | 1 | 0 |
| [`Tencent/tdesign-miniprogram`](https://github.com/Tencent/tdesign-miniprogram) | 1823 | 3 | 1 | 0 |
| [`astral-sh/ruff-vscode`](https://github.com/astral-sh/ruff-vscode) | 1692 | 1 | 1 | 0 |
| [`add2cal/add-to-calendar-button`](https://github.com/add2cal/add-to-calendar-button) | 1493 | 1 | 1 | 0 |
| [`libredb/libredb-studio`](https://github.com/libredb/libredb-studio) | 1431 | 1 | 1 | 0 |
| [`Tencent/tdesign-react`](https://github.com/Tencent/tdesign-react) | 994 | 4 | 1 | 2 |
| [`react-component/select`](https://github.com/react-component/select) | 940 | 2 | 1 | 1 |
| [`PostHog/posthog-js`](https://github.com/PostHog/posthog-js) | 728 | 1 | 1 | 0 |
| [`Tencent/tdesign-mobile-vue`](https://github.com/Tencent/tdesign-mobile-vue) | 443 | 1 | 1 | 0 |
| [`OpsiMate/OpsiMate`](https://github.com/OpsiMate/OpsiMate) | 323 | 1 | 1 | 0 |
| [`ant-design/ant-design-cli`](https://github.com/ant-design/ant-design-cli) | 279 | 1 | 1 | 0 |
| [`VisActor/VRender`](https://github.com/VisActor/VRender) | 264 | 1 | 1 | 0 |
| [`agentic-ai-java/argi`](https://github.com/agentic-ai-java/argi) | 160 | 1 | 1 | 0 |
| [`wandb/rai-toolkit`](https://github.com/wandb/rai-toolkit) | 47 | 1 | 1 | 0 |
| [`ant-design/x-markdown-mini`](https://github.com/ant-design/x-markdown-mini) | 34 | 1 | 1 | 0 |
| [`NimbleBrainInc/nimblebrain`](https://github.com/NimbleBrainInc/nimblebrain) | 29 | 1 | 1 | 0 |
| [`alibaba/loongsuite-js`](https://github.com/alibaba/loongsuite-js) | 26 | 1 | 1 | 0 |
| [`KnobanLabs/MeshCore-Desktop`](https://github.com/KnobanLabs/MeshCore-Desktop) | 11 | 1 | 1 | 0 |
| [`Tnsor-Labs/brokoli`](https://github.com/Tnsor-Labs/brokoli) | 8 | 1 | 1 | 0 |
| [`AubaidFarrukh/smart-retry`](https://github.com/AubaidFarrukh/smart-retry) | 2 | 1 | 1 | 0 |
| [`exactml/marginal`](https://github.com/exactml/marginal) | 2 | 1 | 1 | 0 |
| [`theaiteam-dev/conduit`](https://github.com/theaiteam-dev/conduit) | 0 | 1 | 1 | 0 |

</details>

<details>
<summary><strong>🧾 85 projects with open PRs or PRs closed without merge</strong></summary>

| Project | ⭐ | PRs | ✅ Merged | 🚀 Open |
|:---|:---:|:---:|:---:|:---:|
| [`bytedance/UI-TARS-desktop`](https://github.com/bytedance/UI-TARS-desktop) | 39601 | 9 | 0 | 8 |
| [`MiniMax-AI/skills`](https://github.com/MiniMax-AI/skills) | 14033 | 5 | 0 | 5 |
| [`adobe/react-spectrum`](https://github.com/adobe/react-spectrum) | 16175 | 4 | 0 | 4 |
| [`MiniMax-AI/Mini-Agent`](https://github.com/MiniMax-AI/Mini-Agent) | 3098 | 4 | 0 | 4 |
| [`MiniMax-AI/MiniMax-MCP-JS`](https://github.com/MiniMax-AI/MiniMax-MCP-JS) | 135 | 4 | 0 | 4 |
| [`Tencent/vConsole`](https://github.com/Tencent/vConsole) | 17549 | 3 | 0 | 3 |
| [`freshframework/fresh`](https://github.com/freshframework/fresh) | 13763 | 3 | 0 | 3 |
| [`alibaba/formily`](https://github.com/alibaba/formily) | 12596 | 3 | 0 | 3 |
| [`didi/LogicFlow`](https://github.com/didi/LogicFlow) | 11819 | 3 | 0 | 3 |
| [`huggingface/chat-ui`](https://github.com/huggingface/chat-ui) | 11091 | 4 | 0 | 3 |
| [`ecomfe/zrender`](https://github.com/ecomfe/zrender) | 6320 | 3 | 0 | 3 |
| [`arco-design/arco-design`](https://github.com/arco-design/arco-design) | 5793 | 3 | 0 | 3 |
| [`denoland/std`](https://github.com/denoland/std) | 3557 | 3 | 0 | 3 |
| [`MiniMax-AI/cli`](https://github.com/MiniMax-AI/cli) | 2288 | 6 | 0 | 3 |
| [`payloadcms/payload`](https://github.com/payloadcms/payload) | 46395 | 2 | 0 | 2 |
| [`MoonshotAI/kimi-cli`](https://github.com/MoonshotAI/kimi-cli) | 11370 | 3 | 0 | 2 |
| [`alibaba/x-render`](https://github.com/alibaba/x-render) | 7847 | 2 | 0 | 2 |
| [`zai-org/GLM-OCR`](https://github.com/zai-org/GLM-OCR) | 7644 | 2 | 0 | 2 |
| [`zai-org/GLM-4`](https://github.com/zai-org/GLM-4) | 7079 | 2 | 0 | 2 |
| [`antvis/X6`](https://github.com/antvis/X6) | 6799 | 2 | 0 | 2 |
| [`deepseek-ai/deepseek-recipe`](https://github.com/deepseek-ai/deepseek-recipe) | 3069 | 4 | 0 | 2 |
| [`Tencent/WeSmartFlow`](https://github.com/Tencent/WeSmartFlow) | 1068 | 2 | 0 | 2 |
| [`MoonshotAI/kimi-agent-sdk`](https://github.com/MoonshotAI/kimi-agent-sdk) | 587 | 2 | 0 | 2 |
| [`MiniMax-AI/OpenAgentCore`](https://github.com/MiniMax-AI/OpenAgentCore) | 406 | 2 | 0 | 2 |
| [`parcel-bundler/parcel`](https://github.com/parcel-bundler/parcel) | 44036 | 1 | 0 | 1 |
| [`streamich/react-use`](https://github.com/streamich/react-use) | 43958 | 1 | 0 | 1 |
| [`continuedev/continue`](https://github.com/continuedev/continue) | 36734 | 1 | 0 | 1 |
| [`alibaba/page-agent`](https://github.com/alibaba/page-agent) | 29814 | 2 | 0 | 1 |
| [`tailwindlabs/headlessui`](https://github.com/tailwindlabs/headlessui) | 28876 | 1 | 0 | 1 |
| [`OtterMind/Chat2DB`](https://github.com/OtterMind/Chat2DB) | 28396 | 1 | 0 | 1 |
| [`zai-org/Open-AutoGLM`](https://github.com/zai-org/Open-AutoGLM) | 26848 | 1 | 0 | 1 |
| [`browserbase/stagehand`](https://github.com/browserbase/stagehand) | 26423 | 1 | 0 | 1 |
| [`ag-ui-protocol/ag-ui`](https://github.com/ag-ui-protocol/ag-ui) | 23966 | 1 | 0 | 1 |
| [`desktop/desktop`](https://github.com/desktop/desktop) | 22292 | 1 | 0 | 1 |
| [`QwenLM/Qwen-Agent`](https://github.com/QwenLM/Qwen-Agent) | 17350 | 1 | 0 | 1 |
| [`organicmaps/organicmaps`](https://github.com/organicmaps/organicmaps) | 16449 | 1 | 0 | 1 |
| [`TanStack/router`](https://github.com/TanStack/router) | 15500 | 2 | 0 | 1 |
| [`lynx-family/lynx`](https://github.com/lynx-family/lynx) | 15334 | 1 | 0 | 1 |
| [`alibaba/spring-ai-alibaba`](https://github.com/alibaba/spring-ai-alibaba) | 11287 | 1 | 0 | 1 |
| [`evidence-dev/evidence`](https://github.com/evidence-dev/evidence) | 7226 | 1 | 0 | 1 |
| [`jd-opensource/nutui`](https://github.com/jd-opensource/nutui) | 6513 | 1 | 0 | 1 |
| [`jd-opensource/micro-app`](https://github.com/jd-opensource/micro-app) | 6264 | 1 | 0 | 1 |
| [`coze-dev/coze-loop`](https://github.com/coze-dev/coze-loop) | 5834 | 1 | 0 | 1 |
| [`web-infra-dev/modern.js`](https://github.com/web-infra-dev/modern.js) | 5056 | 1 | 0 | 1 |
| [`Tencent/tmagic-editor`](https://github.com/Tencent/tmagic-editor) | 4970 | 1 | 0 | 1 |
| [`alibaba/ChatUI`](https://github.com/alibaba/ChatUI) | 4470 | 1 | 0 | 1 |
| [`zai-org/GLM-4.5`](https://github.com/zai-org/GLM-4.5) | 4431 | 1 | 0 | 1 |
| [`VisActor/VTable`](https://github.com/VisActor/VTable) | 3705 | 1 | 0 | 1 |
| [`arco-design/arco-design-vue`](https://github.com/arco-design/arco-design-vue) | 3127 | 1 | 0 | 1 |
| [`opentiny/tiny-engine`](https://github.com/opentiny/tiny-engine) | 2792 | 1 | 0 | 1 |
| [`antvis/S2`](https://github.com/antvis/S2) | 1701 | 1 | 0 | 1 |
| [`MiniMax-AI/MiniMax-MCP`](https://github.com/MiniMax-AI/MiniMax-MCP) | 1622 | 1 | 0 | 1 |
| [`react-component/table`](https://github.com/react-component/table) | 1370 | 1 | 0 | 1 |
| [`MiniMax-AI/OpenRoom`](https://github.com/MiniMax-AI/OpenRoom) | 1275 | 1 | 0 | 1 |
| [`Tencent/tdesign-vue`](https://github.com/Tencent/tdesign-vue) | 1036 | 1 | 0 | 1 |
| [`XiaoMi/hiui`](https://github.com/XiaoMi/hiui) | 880 | 1 | 0 | 1 |
| [`zai-org/Synapse`](https://github.com/zai-org/Synapse) | 546 | 1 | 0 | 1 |
| [`MetaGLM/zhipuai-sdk-python-v4`](https://github.com/MetaGLM/zhipuai-sdk-python-v4) | 198 | 1 | 0 | 1 |
| [`DSpace/dspace-angular`](https://github.com/DSpace/dspace-angular) | 183 | 1 | 0 | 1 |
| [`zai-org/zcode-plugins`](https://github.com/zai-org/zcode-plugins) | 176 | 2 | 0 | 1 |
| [`NervJS/taro-project-templates`](https://github.com/NervJS/taro-project-templates) | 92 | 1 | 0 | 1 |
| [`MetaGLM/zhipuai-sdk-nodejs-v4`](https://github.com/MetaGLM/zhipuai-sdk-nodejs-v4) | 64 | 1 | 0 | 1 |
| [`NervJS/taro-docs`](https://github.com/NervJS/taro-docs) | 32 | 1 | 0 | 1 |
| [`ChatGPTNextWeb/NextChat`](https://github.com/ChatGPTNextWeb/NextChat) | 88980 | 1 | 0 | 0 |
| [`vitejs/vite`](https://github.com/vitejs/vite) | 85057 | 1 | 0 | 0 |
| [`code-yeongyu/oh-my-openagent`](https://github.com/code-yeongyu/oh-my-openagent) | 71648 | 1 | 0 | 0 |
| [`TanStack/query`](https://github.com/TanStack/query) | 50866 | 1 | 0 | 0 |
| [`langchain-ai/langgraph`](https://github.com/langchain-ai/langgraph) | 46822 | 1 | 0 | 0 |
| [`trpc/trpc`](https://github.com/trpc/trpc) | 41112 | 1 | 0 | 0 |
| [`floating-ui/floating-ui`](https://github.com/floating-ui/floating-ui) | 33112 | 1 | 0 | 0 |
| [`recharts/recharts`](https://github.com/recharts/recharts) | 27970 | 1 | 0 | 0 |
| [`vitest-dev/vitest`](https://github.com/vitest-dev/vitest) | 17685 | 2 | 0 | 0 |
| [`typescript-eslint/typescript-eslint`](https://github.com/typescript-eslint/typescript-eslint) | 16515 | 4 | 0 | 0 |
| [`umijs/umi`](https://github.com/umijs/umi) | 16059 | 1 | 0 | 0 |
| [`assistant-ui/assistant-ui`](https://github.com/assistant-ui/assistant-ui) | 13785 | 1 | 0 | 0 |
| [`deepseek-ai/DeepEP`](https://github.com/deepseek-ai/DeepEP) | 10556 | 1 | 0 | 0 |
| [`ant-design/pro-components`](https://github.com/ant-design/pro-components) | 4874 | 2 | 0 | 0 |
| [`npmx-dev/npmx.dev`](https://github.com/npmx-dev/npmx.dev) | 3704 | 3 | 0 | 0 |
| [`eclipse-paho/paho.mqtt.golang`](https://github.com/eclipse-paho/paho.mqtt.golang) | 3140 | 1 | 0 | 0 |
| [`Gamote/lottie-react`](https://github.com/Gamote/lottie-react) | 971 | 1 | 0 | 0 |
| [`w3c/aria`](https://github.com/w3c/aria) | 763 | 1 | 0 | 0 |
| [`web-infra-dev/rstest`](https://github.com/web-infra-dev/rstest) | 534 | 2 | 0 | 0 |
| [`astral-sh/ty-vscode`](https://github.com/astral-sh/ty-vscode) | 391 | 1 | 0 | 0 |
| [`pnpm/pnpm.io`](https://github.com/pnpm/pnpm.io) | 314 | 1 | 0 | 0 |
| [`Backblaze/b2-mcp`](https://github.com/Backblaze/b2-mcp) | 52 | 1 | 0 | 0 |

</details>
<!--END_SECTION:oss-footprint-->

## Contact

[Interactive portfolio](https://dvd233.github.io/) · [Open-source cases in Chinese](https://dvd233.github.io/read/#work)

[z1403594118@gmail.com](mailto:z1403594118@gmail.com) · [dvd@linux.do](mailto:dvd@linux.do)

## GitHub activity

<details>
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
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/spectral-snake-fallback.svg">
    <source class="contribution-snake-source" media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dvd233/dvd233/output/github-contribution-grid-snake-dark.svg">
    <source class="contribution-snake-source" media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dvd233/dvd233/output/github-contribution-grid-snake.svg">
    <img class="contribution-snake" src="assets/spectral-snake-fallback.svg" width="100%" alt="GitHub contribution snake. The animation follows dvd233’s public activity. The static illustration uses the spectrum colors.">
  </picture>
</p>

</details>

<p align="center">
  <a href="#user-content-dvd--ai-full-stack-engineer"><picture>
    <source media="(min-width: 1280px) and (prefers-reduced-motion: reduce)" srcset="assets/footer-card.svg" width="846" height="69">
    <source media="(min-width: 1280px)" srcset="assets/footer-card.svg#motion" width="846" height="69">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 650px)" srcset="assets/footer-compact.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/footer-card.svg">
    <source media="(max-width: 650px)" srcset="assets/footer-compact.svg#motion">
    <img class="footer-card" src="assets/footer-card.svg#motion" width="100%" alt="Back to top · 400–700 nm wavelength scale"></picture></a>
</p>
