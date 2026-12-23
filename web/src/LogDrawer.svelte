<script>
  /** 底部日志抽屉：SSE-over-POST 流式 + 轮询兜底；follow() 供 App 调用。 */
  import { streamJob } from "./api.js";
  import { ansiToHtml, stripAnsi } from "./ansi.js";

  let open = $state(false);
  let title = $state("-");
  let status = $state("-");
  /** @type {{raw: string, html: string}[]} */
  let lines = $state([]);
  let box = $state(null);
  let copyState = $state(""); // "" | "ok" | "err"
  let copyTimer = null;
  /** 上一个跟踪流的取消器：连续跑任务时先断旧流，避免两条流交织写同一日志 */
  let curAbort = null;
  const MAX_LINES = 5000;

  async function copyLogs() {
    if (!lines.length) return;
    const text = lines.map(l => stripAnsi(l.raw)).join("\n");
    let ok = false;
    try {
      if (navigator.clipboard?.writeText) {
        await navigator.clipboard.writeText(text);
        ok = true;
      }
    } catch { /* 非安全上下文或权限被拒，降级 execCommand */ }
    if (!ok) {
      const ta = document.createElement("textarea");
      ta.value = text;
      ta.style.cssText = "position:fixed;left:-9999px;opacity:0";
      document.body.appendChild(ta);
      ta.select();
      try { ok = document.execCommand("copy"); } catch { ok = false; }
      ta.remove();
    }
    copyState = ok ? "ok" : "err";
    clearTimeout(copyTimer);
    copyTimer = setTimeout(() => { copyState = ""; }, 1500);
  }

  /** @param {string} msg */
  function append(msg) {
    // ANSI 染色在入列时转换一次（行数多时避免重复解析）；超限成对裁剪（raw/html 同源）
    lines.push({ raw: String(msg), html: ansiToHtml(msg) });
    if (lines.length > MAX_LINES) lines.splice(0, lines.length - MAX_LINES);
    if (box) requestAnimationFrame(() => { box.scrollTop = box.scrollHeight; });
  }

  /**
   * 跟踪一个任务到终态。
   * @param {string} id
   * @param {string} t
   * @param {{ onNode?: (nodeStatus: Record<string,string> | null) => void, onNodeInputs?: (nodeInputs: Record<string, Record<string,string>> | null) => void, onNodeOutputs?: (nodeOutputs: Record<string,string> | null) => void }} [hooks] 节点状态/实时输入/原始输出回调
   */
  export async function follow(id, t, hooks = {}) {
    curAbort?.abort();
    curAbort = new AbortController();
    const signal = curAbort.signal;
    title = t; lines.length = 0; status = "运行中"; copyState = ""; open = true;
    await streamJob(id, {
      log: append,
      status: (st, err) => { status = (st === "ok" ? "成功" : st === "failed" ? "失败" : st); if (err) append(`[Failed] ${err}`); },
      node: ns => hooks.onNode?.(ns),
      nodeInputs: ni => hooks.onNodeInputs?.(ni),
      nodeOutputs: no => hooks.onNodeOutputs?.(no),
      end: () => {},
    }, signal);
    if (status !== "失败") append("[Done] 任务结束");
  }
</script>

{#if open}
  <div class="logpanel">
    <div class="bar">
      <span class="t">{title}</span>
      <span class="st {(status === '成功') ? 'ok' : (status === '失败') ? 'failed' : ''}">{status}</span>
      <button style="margin-left:auto" disabled={!lines.length} onclick={copyLogs}>
        {copyState === "ok" ? "已复制" : copyState === "err" ? "复制失败" : "复制日志"}
      </button>
      <button onclick={() => (open = false)}>关闭</button>
    </div>
    <div class="lines" bind:this={box}>
      {#each lines as l}
        <div class:l-err={/\[(ERROR|Failed|WARN)/.test(l.raw)}>{@html l.html}</div>
      {/each}
    </div>
  </div>
{/if}

<style>
  .logpanel { height: 38vh; min-height: 160px; background: var(--panel); border-top: 1px solid var(--line);
    display: flex; flex-direction: column; }
  .bar { display: flex; align-items: center; gap: 10px; padding: 5px 14px; border-bottom: 1px solid var(--line); }
  .t { font-weight: 600; font-size: 13px; }
  .st { font-size: 12px; border: 1px solid var(--line); border-radius: 999px; padding: 0 10px; }
  .st.ok { color: var(--ok); border-color: var(--ok); }
  .st.failed { color: var(--err); border-color: var(--err); }
  .lines { flex: 1; overflow: auto; padding: 8px 14px; font: 12px/1.5 var(--mono); white-space: pre-wrap; word-break: break-all; }
  .l-err { color: var(--err); }
</style>
