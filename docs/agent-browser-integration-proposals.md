# Extension x agent-browser 整合方案

> 三種將 Instagram Download Browser Extension 搭配 [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) 使用的開發方案。

---

## 背景分析

### agent-browser 核心能力

| 能力 | 說明 |
|------|------|
| `--extension` 旗標 | 可載入未打包的瀏覽器擴充功能（可重複使用，支援多個） |
| CDP 連線 | 透過 `--cdp <port\|url>` 連接既有 Chrome 實例 |
| Snapshot | 產生 Accessibility Tree，AI Agent 可用 ref 操作元素 |
| `--json` 輸出 | 所有指令皆支援結構化 JSON 輸出 |
| Batch 模式 | 透過 stdin pipe JSON 陣列批次執行指令 |
| 雲端供應商 | 支援 Browserbase、Browserless 等遠端瀏覽器 |

### 本 Extension 核心架構

- **Content Script**：每 1.5 秒輪詢頁面，偵測貼文/限動/Reels，注入下載按鈕
- **Background Service Worker**：接收 XHR 攔截資料，快取至 `chrome.storage`
- **XHR 攔截**：透過 `inject.ts` + `xhr.ts` 攔截 Instagram 內部 API 回應
- **下載邏輯**：`getUrlFromInfoApi()` 呼叫 `i.instagram.com/api/v1/media/{id}/info/`
- **支援範圍**：貼文、輪播、限動、Reels、Highlights、Threads

---

## 方案一：直接載入 Extension（最快上手）

### 概念

利用 agent-browser 的 `--extension` 旗標直接載入本 Extension，再透過 CLI 指令操控瀏覽器，點擊 Extension 注入的下載按鈕。

### 架構圖

```
┌─────────────────────────────────────────────────┐
│  AI Agent / Script                              │
│  (Node.js / Python / Shell)                     │
│                                                 │
│  agent-browser open "instagram.com/p/xxx"       │
│  agent-browser snapshot -i --json               │
│  agent-browser click @download-btn              │
│  agent-browser screenshot result.png            │
└──────────────────┬──────────────────────────────┘
                   │ CLI / Batch JSON
                   ▼
┌─────────────────────────────────────────────────┐
│  agent-browser daemon (Rust)                    │
│  --extension ./dist/chrome                      │
│                                                 │
│  ┌─────────────────────────────────────────┐    │
│  │  Chrome (headless)                      │    │
│  │  ┌─────────────────────────────────┐    │    │
│  │  │  Instagram Page                 │    │    │
│  │  │  + Extension Content Script     │    │    │
│  │  │  + 注入的下載按鈕              │    │    │
│  │  └─────────────────────────────────┘    │    │
│  │  ┌─────────────────────────────────┐    │    │
│  │  │  Extension Background Worker    │    │    │
│  │  │  (XHR 攔截 + Storage 快取)     │    │    │
│  │  └─────────────────────────────────┘    │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

### 工作流程

```bash
# 1. 啟動 agent-browser 並載入 Extension
agent-browser --extension ./dist/chrome

# 2. 登入 Instagram（可用 state load 載入已存的 cookie）
agent-browser state load ./instagram-auth.json

# 3. 導航到目標頁面
agent-browser open "https://www.instagram.com/p/ABC123/"

# 4. 等待 Extension 注入按鈕（Content Script 每 1.5 秒執行）
agent-browser wait 2000

# 5. 取得頁面快照，找到下載按鈕
agent-browser snapshot -i --json

# 6. 點擊下載按鈕
agent-browser click @e42  # ref 對應 Extension 注入的按鈕

# 7. 批次處理多個貼文
echo '[
  ["open", "https://www.instagram.com/p/DEF456/"],
  ["wait", "2000"],
  ["snapshot", "-i", "--json"],
  ["click", "@e42"]
]' | agent-browser batch --json
```

### 需要的開發工作

1. **Extension 改動（小幅）**：
   - 為注入的按鈕加上穩定的 `data-testid` 或 `aria-label`，讓 agent-browser 的 snapshot 能可靠地找到
   - 在 `src/content/button.ts` 中加入 `aria-label="Download media"` 屬性
   - 考慮增加 headless 模式偵測，自動觸發下載而非依賴 UI 互動

2. **Agent Script（新建）**：
   - 建立 `agent/` 目錄，放置自動化腳本
   - `agent/download.ts`：封裝 agent-browser CLI 呼叫
   - `agent/batch-download.ts`：批次下載多個貼文的邏輯
   - `agent/auth.ts`：處理 Instagram 登入與 cookie 管理

3. **下載路徑處理**：
   - headless 模式下 `downloadResource()` 使用 blob URL 觸發下載
   - 需設定 Chrome 下載目錄：`agent-browser configure --download-dir ./downloads`
   - 或修改 Extension 改為直接寫入檔案

### 優點

- **開發量最少**：Extension 幾乎不需改動
- **完整功能**：XHR 攔截、storage 快取等所有既有功能都可用
- **快速驗證**：可在數小時內完成 POC

### 缺點

- **依賴 UI 注入**：下載按鈕的位置依賴 Instagram DOM 結構
- **Headless 下載問題**：blob URL 下載在 headless 模式可能需額外處理
- **效率偏低**：每次都要等 Content Script 輪詢注入按鈕

### 預估檔案變更

```
src/content/button.ts         # 加入 aria-label / data-testid
agent/download.ts             # 新建：單一下載腳本
agent/batch-download.ts       # 新建：批次下載腳本
agent/auth.ts                 # 新建：認證管理
agent/config.ts               # 新建：agent-browser 設定
```

---

## 方案二：核心邏輯抽離 + agent-browser 導航（最佳架構）

### 概念

將 Extension 的**媒體偵測與下載邏輯**抽離為獨立模組（`core/`），agent-browser 負責瀏覽器導航與認證，核心模組負責 API 呼叫與下載。Extension 和 Agent 共用同一套核心邏輯。

### 架構圖

```
┌──────────────────────────────────────────────────────────────┐
│  共用核心模組 (core/)                                        │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ media-       │  │ api-client   │  │ downloader        │  │
│  │ detector.ts  │  │ .ts          │  │ .ts               │  │
│  │              │  │              │  │                   │  │
│  │ - detectType │  │ - getMedia   │  │ - downloadFile    │  │
│  │ - parseUrl   │  │   Info()     │  │ - formatFilename  │  │
│  │ - extractId  │  │ - getStories │  │ - saveToDir       │  │
│  └──────────────┘  │ - getReels   │  └───────────────────┘  │
│                    └──────────────┘                          │
└──────────────────┬───────────────────────┬──────────────────┘
                   │                       │
          ┌────────▼────────┐     ┌────────▼─────────┐
          │  Browser        │     │  Agent Mode       │
          │  Extension      │     │  (agent/)         │
          │                 │     │                   │
          │  content/       │     │  Uses agent-      │
          │  background/    │     │  browser for:     │
          │  popup/         │     │  - Navigation     │
          │                 │     │  - Auth / Cookies  │
          │  UI 按鈕 +      │     │  - Page HTML      │
          │  使用者互動     │     │  extraction       │
          │                 │     │                   │
          │  呼叫 core/    │     │  呼叫 core/       │
          │  進行下載      │     │  進行下載         │
          └─────────────────┘     └───────────────────┘
```

### 核心模組設計

```typescript
// core/media-detector.ts
export interface MediaTarget {
  type: 'post' | 'reel' | 'story' | 'highlight' | 'threads';
  shortcode: string;
  mediaId?: string;
  username?: string;
}

export function detectMediaType(url: string): MediaTarget | null;
export function extractShortcode(url: string): string;
export function extractMediaId(html: string): string;

// core/api-client.ts
export interface MediaInfo {
  urls: { url: string; type: 'image' | 'video'; width: number; height: number }[];
  username: string;
  timestamp: number;
  caption?: string;
}

export async function getMediaInfo(mediaId: string, appId: string): Promise<MediaInfo>;
export async function getStories(userId: string, appId: string): Promise<MediaInfo[]>;
export async function getReels(reelId: string, appId: string): Promise<MediaInfo>;

// core/downloader.ts
export interface DownloadOptions {
  outputDir: string;
  filenameFormat: string;
  datetimeFormat: string;
}

export async function downloadMedia(info: MediaInfo, options: DownloadOptions): Promise<string[]>;
```

### Agent Mode 工作流程

```typescript
// agent/instagram-agent.ts
import { detectMediaType } from '../core/media-detector';
import { getMediaInfo } from '../core/api-client';
import { downloadMedia } from '../core/downloader';
import { execSync } from 'child_process';

class InstagramAgent {
  private agentBrowser(cmd: string): string {
    return execSync(`agent-browser ${cmd} --json`, { encoding: 'utf-8' });
  }

  async login(authFile: string) {
    this.agentBrowser(`state load ${authFile}`);
  }

  async download(url: string, outputDir: string) {
    // 1. 用 agent-browser 導航取得頁面資訊
    this.agentBrowser(`open "${url}"`);

    // 2. 取得頁面 HTML 以擷取 appId 和 mediaId
    const html = this.agentBrowser('get html body');
    const snapshot = this.agentBrowser('snapshot --json');

    // 3. 用核心模組解析
    const target = detectMediaType(url);
    const appId = extractAppId(html);
    const mediaId = extractMediaId(html);

    // 4. 直接呼叫 Instagram API（不需 Extension）
    const info = await getMediaInfo(mediaId, appId);

    // 5. 下載到本地
    await downloadMedia(info, { outputDir, filenameFormat: '{username}-{datetime}-{id}', datetimeFormat: 'YYYYMMDD_HHmmss' });
  }

  async batchDownload(urls: string[], outputDir: string) {
    for (const url of urls) {
      await this.download(url, outputDir);
    }
  }
}
```

### 需要的開發工作

1. **核心模組抽離（中等工作量）**：
   - 從 `src/content/utils.ts` 抽出 `getUrlFromInfoApi()` → `core/api-client.ts`
   - 從 `src/content/index.ts` 抽出 URL 解析邏輯 → `core/media-detector.ts`
   - 從 `src/content/utils.ts` 抽出 `downloadResource()` → `core/downloader.ts`
   - 新增 Node.js 相容的 fetch（Extension 用 browser fetch，Agent 用 node-fetch）

2. **Extension 重構**：
   - `src/content/utils.ts` 改為呼叫 `core/` 模組
   - `src/content/post.ts`、`stories.ts` 等改為使用 `core/api-client.ts`
   - 保留 UI 注入邏輯在 content script 中

3. **Agent Script**：
   - `agent/instagram-agent.ts`：主要 Agent 類別
   - `agent/cli.ts`：CLI 介面，支援 `--url`、`--batch-file`、`--output-dir`
   - `agent/auth-manager.ts`：cookie/session 管理

4. **Build 設定更新**：
   - `esbuild.config.mjs` 增加 `core/` 模組的 build target
   - 新增 agent mode 的 build target（Node.js 環境）

### 優點

- **最佳程式碼重用**：Extension 和 Agent 共用核心邏輯
- **不依賴 DOM 注入**：Agent 直接呼叫 API，不需等按鈕注入
- **高效率**：省略 UI 渲染，直接取得媒體 URL
- **可測試性高**：核心模組可獨立單元測試
- **可擴展**：未來可支援 CLI-only 模式（不需瀏覽器）

### 缺點

- **開發量較大**：需重構既有程式碼
- **維護兩套 build**：Extension build + Agent build
- **API 認證**：Agent 模式需要自行取得 `X-IG-App-ID` 和 cookies

### 預估檔案變更

```
core/media-detector.ts        # 新建：URL 解析 & 媒體偵測
core/api-client.ts            # 新建：Instagram API 封裝
core/downloader.ts            # 新建：下載邏輯
core/types.ts                 # 新建：共用型別
src/content/utils.ts          # 重構：改用 core/ 模組
src/content/post.ts           # 重構：改用 core/ 模組
src/content/stories.ts        # 重構：改用 core/ 模組
src/content/reels.ts          # 重構：改用 core/ 模組
agent/instagram-agent.ts      # 新建：Agent 主邏輯
agent/cli.ts                  # 新建：CLI 入口
agent/auth-manager.ts         # 新建：認證管理
esbuild.config.mjs            # 修改：新增 build targets
package.json                  # 修改：新增 agent 相關 scripts
```

---

## 方案三：CDP Bridge 雙向通訊（最強整合）

### 概念

透過 agent-browser 的 CDP（Chrome DevTools Protocol）連線能力，建立 Extension 與外部 Agent 之間的**雙向通訊橋接**。Extension 在瀏覽器內運作，Agent 透過 CDP 傳送指令與接收結果。

### 架構圖

```
┌─────────────────────────────────────────────────────────────────┐
│  AI Agent / Orchestrator                                        │
│                                                                 │
│  ┌──────────────────────────────┐                               │
│  │  agent-bridge-client.ts     │                                │
│  │                              │                               │
│  │  - sendCommand()             │                               │
│  │  - onResult()                │                               │
│  │  - batchDownload()           │                               │
│  └──────────────┬───────────────┘                               │
│                 │                                                │
│                 │  agent-browser CLI                             │
│                 │  (evaluate / CDP)                              │
│                 ▼                                                │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Chrome + Extension                                      │   │
│  │                                                          │   │
│  │  ┌──────────────────────────────────────────────────┐    │   │
│  │  │  Background Service Worker                       │    │   │
│  │  │                                                  │    │   │
│  │  │  ┌─────────────────────────────────────────┐     │    │   │
│  │  │  │  agent-bridge.ts (新增)                 │     │    │   │
│  │  │  │                                         │     │    │   │
│  │  │  │  chrome.runtime.onMessageExternal       │     │    │   │
│  │  │  │  ──────────────────────────────         │     │    │   │
│  │  │  │  接收指令：                             │     │    │   │
│  │  │  │  { action: "download",                  │     │    │   │
│  │  │  │    url: "instagram.com/p/xxx" }         │     │    │   │
│  │  │  │                                         │     │    │   │
│  │  │  │  回傳結果：                             │     │    │   │
│  │  │  │  { status: "success",                   │     │    │   │
│  │  │  │    files: ["photo1.jpg"] }              │     │    │   │
│  │  │  └─────────────────────────────────────────┘     │    │   │
│  │  │                                                  │    │   │
│  │  │  既有功能：XHR 攔截 + Storage 快取              │    │   │
│  │  └──────────────────────────────────────────────────┘    │   │
│  │                                                          │   │
│  │  ┌──────────────────────────────────────────────────┐    │   │
│  │  │  Content Script (既有)                           │    │   │
│  │  │  + agent-content-bridge.ts (新增)                │    │   │
│  │  │  接收 background 轉發的指令，執行頁面操作       │    │   │
│  │  └──────────────────────────────────────────────────┘    │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 通訊協定設計

```typescript
// 指令格式（Agent → Extension）
interface AgentCommand {
  id: string;                    // 唯一指令 ID
  action: 'download' | 'getMediaInfo' | 'batchDownload' | 'getStatus' | 'configure';
  payload: {
    url?: string;                // 目標 URL
    urls?: string[];             // 批次 URL
    outputFormat?: string;       // 檔名格式
    settings?: Record<string, any>; // 設定
  };
}

// 結果格式（Extension → Agent）
interface AgentResult {
  id: string;                    // 對應指令 ID
  status: 'success' | 'error' | 'progress';
  data?: {
    files?: { filename: string; url: string; type: string }[];
    mediaInfo?: MediaInfo;
    progress?: { current: number; total: number };
  };
  error?: string;
}
```

### 實作方式

```typescript
// src/background/agent-bridge.ts（Extension 端）
const AGENT_COMMANDS: Record<string, Function> = {
  async download({ url }: { url: string }): Promise<AgentResult> {
    // 1. 通知 content script 導航至目標頁面
    const tab = await chrome.tabs.create({ url, active: false });

    // 2. 等待頁面載入 + content script 注入完成
    await waitForTabReady(tab.id);

    // 3. 發送下載指令給 content script
    const result = await chrome.tabs.sendMessage(tab.id, {
      type: 'agent-download',
      url
    });

    // 4. 回傳結果
    return { status: 'success', data: { files: result.files } };
  },

  async getMediaInfo({ url }: { url: string }): Promise<AgentResult> {
    // 直接呼叫 Instagram API 取得媒體資訊（不需導航）
    const mediaId = extractMediaIdFromUrl(url);
    const info = await fetchMediaInfo(mediaId);
    return { status: 'success', data: { mediaInfo: info } };
  },

  async batchDownload({ urls }: { urls: string[] }): Promise<AgentResult> {
    const results = [];
    for (const url of urls) {
      results.push(await this.download({ url }));
    }
    return { status: 'success', data: { files: results.flatMap(r => r.data.files) } };
  }
};

// 監聽來自 Agent 的指令（透過 CDP evaluate 注入）
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.source === 'agent-bridge') {
    const handler = AGENT_COMMANDS[message.action];
    if (handler) {
      handler(message.payload).then(sendResponse);
      return true; // 非同步回應
    }
  }
});
```

```typescript
// agent/agent-bridge-client.ts（Agent 端）
import { execSync } from 'child_process';

class AgentBridgeClient {
  private commandId = 0;

  /**
   * 透過 agent-browser evaluate 在瀏覽器中執行 JS，
   * 藉此與 Extension 的 background script 通訊
   */
  private async sendToExtension(command: AgentCommand): Promise<AgentResult> {
    const js = `
      new Promise((resolve) => {
        chrome.runtime.sendMessage(
          "${EXTENSION_ID}",
          ${JSON.stringify(command)},
          (response) => resolve(response)
        );
      });
    `;

    const result = this.agentBrowser(`evaluate '${js}'`);
    return JSON.parse(result);
  }

  async download(url: string): Promise<AgentResult> {
    return this.sendToExtension({
      id: `cmd-${++this.commandId}`,
      action: 'download',
      payload: { url }
    });
  }

  async getMediaInfo(url: string): Promise<AgentResult> {
    return this.sendToExtension({
      id: `cmd-${++this.commandId}`,
      action: 'getMediaInfo',
      payload: { url }
    });
  }

  async batchDownload(urls: string[]): Promise<AgentResult> {
    return this.sendToExtension({
      id: `cmd-${++this.commandId}`,
      action: 'batchDownload',
      payload: { urls }
    });
  }

  private agentBrowser(cmd: string): string {
    return execSync(`agent-browser ${cmd} --json`, { encoding: 'utf-8' });
  }
}
```

### 需要的開發工作

1. **Extension 新增 Bridge 模組**：
   - `src/background/agent-bridge.ts`：指令路由與處理
   - `src/content/agent-content-bridge.ts`：Content Script 端橋接
   - 更新 `manifest.chrome.json`：加入 `externally_connectable` 設定

2. **Agent Client**：
   - `agent/agent-bridge-client.ts`：CDP 通訊封裝
   - `agent/orchestrator.ts`：高階工作流程（批次下載、排程等）

3. **協定設計**：
   - 定義完整的指令/回應協定
   - 錯誤處理與重試機制
   - 進度回報（大量下載時）

### 優點

- **雙向通訊**：Agent 可即時取得下載進度與結果
- **完整功能存取**：可使用 Extension 的所有既有功能（XHR 攔截、storage 快取）
- **動態控制**：Agent 可即時修改 Extension 設定
- **事件驅動**：Extension 可主動推送事件給 Agent（如新限動偵測）
- **最強整合度**：Extension 和 Agent 形成完整的自動化系統

### 缺點

- **開發複雜度最高**：需設計通訊協定、處理非同步流程
- **Extension ID 依賴**：`externally_connectable` 需要知道 Extension ID
- **CDP 穩定性**：evaluate 注入的 JS 可能受到 CSP 限制
- **除錯困難**：跨越多層的通訊除錯較複雜

### 預估檔案變更

```
src/background/agent-bridge.ts        # 新建：Bridge 核心邏輯
src/content/agent-content-bridge.ts   # 新建：Content Script Bridge
src/manifest.chrome.json              # 修改：externally_connectable
src/background/chrome.ts              # 修改：整合 bridge
agent/agent-bridge-client.ts          # 新建：Agent 端通訊
agent/orchestrator.ts                 # 新建：工作流程管理
agent/types.ts                        # 新建：共用協定型別
```

---

## 三方案比較總表

| 面向 | 方案一：直接載入 | 方案二：核心抽離 | 方案三：CDP Bridge |
|------|-----------------|-----------------|-------------------|
| **開發難度** | 低 | 中 | 高 |
| **開發時間** | 1-2 天 | 1-2 週 | 2-3 週 |
| **程式碼重用** | 不變 | 高（共用核心） | 中（新增 bridge 層） |
| **效率** | 低（等 UI 注入） | 高（直接 API） | 中（經 CDP 轉發） |
| **功能完整度** | 完整（既有功能） | 需重建部分 | 完整 + 可擴充 |
| **維護性** | 簡單 | 最佳 | 較複雜 |
| **可測試性** | 低 | 高 | 中 |
| **擴展性** | 低 | 高（可獨立運作） | 高（事件驅動） |
| **適用場景** | 快速 POC、少量下載 | 長期專案、大量下載 | 即時監控、複雜工作流程 |

## 建議

- **快速驗證**：先用方案一確認 agent-browser + Extension 可行
- **正式開發**：以方案二為主軸，建立乾淨的核心模組架構
- **進階需求**：若需要即時監控或複雜工作流程，在方案二基礎上加入方案三的 bridge 機制

最佳路徑：**方案一 → 方案二 → 方案三**，漸進式演進。
