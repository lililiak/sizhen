<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>文字转拼音</title>
    <style>
      :root {
        color-scheme: light;
        font-family: "PingFang SC", "Microsoft YaHei", "Noto Sans CJK SC", sans-serif;
      }
      body {
        margin: 0;
        padding: 32px;
        background: #f5f6fb;
        color: #1f2937;
      }
      .container {
        max-width: 720px;
        margin: 0 auto;
        background: #fff;
        border-radius: 16px;
        box-shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
        padding: 32px;
      }
      h1 {
        margin: 0 0 8px;
        font-size: 28px;
      }
      p {
        margin: 0 0 24px;
        color: #6b7280;
      }
      label {
        display: block;
        font-weight: 600;
        margin-bottom: 8px;
      }
      textarea {
        width: 100%;
        min-height: 140px;
        resize: vertical;
        padding: 12px 14px;
        border-radius: 12px;
        border: 1px solid #d1d5db;
        font-size: 16px;
        line-height: 1.6;
      }
      .actions {
        display: flex;
        flex-wrap: wrap;
        gap: 12px;
        margin-top: 16px;
      }
      button {
        border: none;
        padding: 10px 18px;
        border-radius: 999px;
        cursor: pointer;
        font-weight: 600;
        font-size: 14px;
      }
      .primary {
        background: #4f46e5;
        color: #fff;
      }
      .ghost {
        background: #eef2ff;
        color: #4338ca;
      }
      .output {
        margin-top: 24px;
        background: #f9fafb;
        border: 1px dashed #cbd5f5;
        border-radius: 12px;
        padding: 16px;
        min-height: 90px;
      }
      .output h2 {
        margin: 0 0 8px;
        font-size: 18px;
      }
      .output pre {
        margin: 0;
        white-space: pre-wrap;
        font-size: 16px;
        line-height: 1.6;
      }
      .hint {
        margin-top: 16px;
        font-size: 12px;
        color: #9ca3af;
      }
    </style>
  </head>
  <body>
    <main class="container">
      <h1>文字转拼音</h1>
      <p>输入中文文字，点击转换即可获得拼音结果。</p>

      <label for="input">输入文字</label>
      <textarea id="input" placeholder="例如：今天心情很好，适合学习拼音。"></textarea>

      <div class="actions">
        <button class="primary" id="convert">转换为拼音</button>
        <button class="ghost" id="copy">复制结果</button>
        <button class="ghost" id="clear">清空</button>
      </div>

      <section class="output" aria-live="polite">
        <h2>拼音结果</h2>
        <pre id="result">等待输入…</pre>
      </section>

      <div class="hint">拼音转换由 pinyin-pro 提供，支持多音字上下文识别。</div>
    </main>

    <script src="https://unpkg.com/pinyin-pro@3.26.0/dist/index.js"></script>
    <script>
      const input = document.getElementById("input");
      const result = document.getElementById("result");
      const convertButton = document.getElementById("convert");
      const copyButton = document.getElementById("copy");
      const clearButton = document.getElementById("clear");

      const toPinyin = (text) =>
        window.pinyinPro.pinyin(text, {
          toneType: "symbol",
          type: "array",
        }).join(" ");

      const updateResult = () => {
        const text = input.value.trim();
        result.textContent = text ? toPinyin(text) : "等待输入…";
      };

      convertButton.addEventListener("click", updateResult);
      input.addEventListener("keydown", (event) => {
        if ((event.metaKey || event.ctrlKey) && event.key === "Enter") {
          updateResult();
        }
      });

      copyButton.addEventListener("click", async () => {
        const text = result.textContent;
        if (!text || text === "等待输入…") {
          return;
        }
        try {
          await navigator.clipboard.writeText(text);
          copyButton.textContent = "已复制";
          setTimeout(() => {
            copyButton.textContent = "复制结果";
          }, 1500);
        } catch (error) {
          alert("复制失败，请手动复制。");
        }
      });

      clearButton.addEventListener("click", () => {
        input.value = "";
        result.textContent = "等待输入…";
      });
    </script>
  </body>
</html>
