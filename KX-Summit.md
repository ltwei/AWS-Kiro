# 🚀 Kiro 規格化開發工作坊：實作練習

## 簡介

在本工作坊中，你將學習如何使用 Kiro 進行規格驅動開發（Spec-driven Development）。與 Vibe Coding 不同的是：

- **Vibe Coding**：給予高層次指令，讓 Kiro 自行決定實作細節，適合快速原型開發和探索性開發
- **Spec Coding**：建立詳細規格文件，將複雜功能拆解為可管理的明確任務，提供更好的控制、文件化和迭代開發流程

Kiro 的 Spec 功能讓你能夠正式化設計與實作流程，透過結構化文件迭代需求、設計和實作任務，然後再讓 AI 代理執行實作工作。

這是一個完全實作導向的工作坊。透過一系列練習，你將設計、開發並部署與 Vibe Coding 工作坊相同的網頁射擊遊戲，但採用更結構化、規格驅動的方式。完成後，你將擁有一個功能完整的應用程式。

### 📋 前置需求

- 已安裝並執行 Kiro IDE（https://kiro.dev/downloads）
- 擁有 S3 和 CloudFront 存取權限的 AWS 帳號
- 已設定 AWS CLI（用於部署）
- 安裝 uv 套件管理工具（https://docs.astral.sh/uv/getting-started/installation）

**登入 Kiro**

<img width="360" height="400" alt="Screenshot 2025-11-13 at 11 11 34 AM" src="https://github.com/user-attachments/assets/71931a48-515a-46a4-878c-73b4d987bb87" />

**登出 Kiro** 

- 點擊左下角的帳號資訊
<img width="351" height="169" alt="Screenshot 2025-09-03 at 9 04 27 AM" src="https://github.com/user-attachments/assets/a004b61d-efcf-4159-bd1f-3d578db137e4" />

### 建立專案資料夾

- 在你的電腦上建立一個名為 `Kiro_workshop` 的資料夾
- 這將成為你的射擊遊戲應用程式的專案工作區

### 在 Kiro 中開啟專案

- 啟動 Kiro IDE
- 點擊「Open a project」按鈕
- 選擇剛才建立的 `Kiro_workshop` 資料夾
- Kiro 將初始化專案工作區

<img width="472" height="360" alt="image" src="https://github.com/user-attachments/assets/98371ca9-9c91-48ab-a978-b7ed09e6080c" />

### 存取 Let's Build 功能

- 在 Kiro 中，導航至「Let's build」頁面
- 你將看到兩個可用選項：
  - **Vibe** - 先聊天，後建構。探索想法並在發現需求時迭代
  - **Spec** - 先規劃，後建構。在開始編碼前建立需求和設計
- 將模型設定為「Auto」（或任何其他可用模型）
- 確保 Autopilot 已啟用

<img width="472" height="360" alt="image" src="https://github.com/user-attachments/assets/7a6f1648-f717-4e44-a29a-189d096a70d3" />

## 🚀 練習 1 - 使用 Vibe Coding 建立網頁射擊遊戲或電商網站

> **給初次使用者的提示**：Vibe Coding 是一種快速開發方式，你只需要用自然語言描述想要的功能，Kiro 會自動處理技術細節。這個練習讓你體驗 Vibe Coding 的便利性，之後我們會對比 Spec Coding 的結構化方法。

### 選項 A：網頁射擊遊戲
```
請幫我建立一個使用鍵盤控制的網頁射擊遊戲，包含一個快速說明頁面
```

### 選項 B：電商網站
```
請幫我建立一個簡單的電商網站，包含三個網頁：首頁、產品頁面和購物車頁面
```

## 🚀 練習 2 - 在 Kiro 中啟用/新增 MCP 伺服器

Model Context Protocol (MCP) 透過連接專門的伺服器來擴展 Kiro 的能力，提供額外的工具和上下文。本指南將協助你設定、配置和使用 MCP 伺服器。

> ⚠️ **重要提醒**
> 開始此練習前，請確保你已在環境中安裝 uv 指令。檢查 uv 是否已安裝，可使用以下指令：

```
$ uv self version
```
> 如果尚未安裝，請參考 [Astral 官方文件](https://docs.astral.sh/uv/getting-started/installation) 安裝 uv 指令。

### 2.1 點擊啟用/新增更多 MCP 伺服器

你可以透過 Kiro 公開[文件](https://kiro.dev/docs/mcp/servers/#mcp-server-directory)輕鬆新增 MCP 伺服器，或使用以下配置：

<img width="368" height="268" alt="image" src="https://github.com/user-attachments/assets/0906b563-d0bf-4102-a0f8-332c7d277f97" />

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ],
      "disabled": false
    },
    "Context7": {
      "command": "npx",
      "args": [
        "-y",
        "@upstash/context7-mcp",
        "--api-key",
        "ctx7sk-56e70384-f5df-xxxx-xxxx-xxxxxxxx" 
      ],
      "env": {},
      "disabled": false,
      "autoApprove": []
    },
    "web-search": {
      "command": "npx",
      "args": [
        "-y",
        "@brave/brave-search-mcp-server",
        "--transport",
        "stdio"
      ],
      "env": {
        "BRAVE_API_KEY": "your-api-key"
      },
      "disabled": false,
      "autoApprove": []
    },
    "aws-docs": {
      "command": "uvx",
      "args": [
        "awslabs.aws-documentation-mcp-server@latest"
      ],
      "env": {
        "FASTMCP_LOG_LEVEL": "ERROR"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## 🚀 練習 3 - 建立你自己的 Steering 規則

> **給初次使用者的提示**：Steering 規則就像是給 Kiro 的「開發規範手冊」，讓 AI 知道你的團隊慣例和標準，不需要每次對話都重複說明。

### 3.1 將你的開發標準加入全域 Agent Steering

<img width="908" height="669" alt="image" src="https://github.com/user-attachments/assets/3988dbdf-0be4-4e72-816b-4cbb5dcec145" />

在全域 agent steering 中建立 development-standards.md，內容如下：

```markdown
---
inclusion: always
---

# 語言設定

請在所有回覆、程式碼註解、文件和檔案內容中使用繁體中文（Traditional Chinese）。

## 規則
- 所有對話回覆使用繁體中文
- 程式碼註解使用繁體中文
- 文件檔案（README、說明文件等）使用繁體中文
- 變數名稱和函式名稱仍使用英文（遵循程式設計慣例）
- 錯誤訊息和日誌訊息使用繁體中文

## 例外
- 當使用者明確要求使用其他語言時
- 技術術語可保留英文原文，但需要時可加上繁體中文說明

# 開發標準

## 依賴套件管理
- 使用所有函式庫和依賴套件的最新穩定版本
- 在新增依賴套件前，使用 Context7 MCP 伺服器驗證相容性
- 為每個新依賴套件提供明確的商業或技術價值說明
- 優先選擇維護良好且社群活躍的函式庫
- 在專案檔案中記錄版本限制
- 定期移除未使用的依賴套件
- 使用鎖定檔案（lock files）確保跨環境的一致安裝

## 程式碼品質標準
- 絕不建立帶有 `_fixed`、`_clean`、`_backup` 等後綴的重複檔案
- 對現有檔案進行迭代式開發（hooks 會自動處理提交）
- 在程式碼註解中包含相關文件連結
- 遵循特定語言的慣例（CDK 使用 TypeScript，Lambda 使用 Python）
- 使用有意義的變數和函式名稱
- 保持函式簡短並專注於單一職責
- 實作適當的錯誤處理和日誌記錄

## 檔案管理
- 維護清晰的目錄結構
- 在整個專案中使用一致的命名慣例
- 避免在版本控制中包含臨時或備份檔案
- 按功能或領域邏輯組織程式碼
- 將設定檔案放在適當的層級（專案層級 vs 使用者層級）

## 文件撰寫方式
- 維護單一全面的 README，涵蓋包括部署在內的所有面向
- 在可用時透過 MCP 伺服器參考官方來源
- 升級依賴套件時更新文件
- 將文件保持在相關程式碼附近
- 對複雜的業務邏輯使用行內註解
- 記錄 API 端點和資料結構
- 包含設定和部署說明

## 版本控制整合
- 頻繁提交並使用有意義的訊息
- 使用功能分支進行開發
- 保持主分支隨時可部署
- 適當標記發布版本
- 使用 .gitignore 排除生成的檔案和機密資訊

## 品質保證
- 為新功能撰寫測試
- 在提交變更前執行測試
- 一致地使用 linting 和格式化工具
- 對所有變更進行程式碼審查
- 監控程式碼覆蓋率並維持高標準
```

## 🚀 練習 4 - 啟動開發伺服器並測試

```
啟動開發伺服器
```

## 🚀 練習 5 - 在 Kiro 中生成 Steering 文件

Steering 透過 .kiro/steering/ 中的 markdown 檔案為 Kiro 提供專案的持久性知識。無需在每次對話中解釋你的慣例，steering 檔案確保 Kiro 始終遵循你建立的模式、函式庫和標準。

### 5.1 點擊生成基礎 steering 檔案

<img width="735" height="242" alt="Screenshot 2025-11-18 at 8 12 04 AM" src="https://github.com/user-attachments/assets/a676eca5-b4c7-4a6c-90b2-7bea0632489d" />

### 5.2 檢視 Agent Steering 輸出的 markdown 檔案，必要時進行更新

- 產品概覽（product.md）：定義你的產品目的、目標使用者和業務目標
- 技術堆疊（tech.md）：記錄框架、函式庫和技術限制
- 專案結構（structure.md）：概述檔案組織、命名慣例和架構決策

<img width="908" height="669" alt="image" src="https://github.com/user-attachments/assets/1ab7adb6-1f59-4a2d-ba03-fef8ea563160" />

## 🚀 練習 6 - 使用 Spec Coding 進行更全面的實作

> **給初次使用者的提示**：現在你將體驗 Spec Coding 的威力。與 Vibe Coding 不同，Spec Coding 會先建立完整的需求文件、設計文件和任務清單，讓你在實作前就能清楚了解整個專案架構。這種方法特別適合複雜專案或團隊協作。

### 選項 A：網頁射擊遊戲
```
建立一個更全面的現代網頁射擊應用程式，具有以下高階需求：

1) 敵人的血量條或狀態，讓使用者了解還需要多少次攻擊才能擊敗
2) 允許使用者選擇不同角色，請參考：1) Annabelle 2) Joker 3) Jason Voorhees
3) 實作強化道具系統，新增一些隨機道具暫時強化角色。例如射擊更快或射擊範圍更廣，請建立 6 種不同道具，越特別越好，並包含強化道具的說明
```

（選用）
```
網頁應用程式應基於三層式架構，包括：
- 展示層（客戶端）：React + Canvas / WebGL，用於輸入處理和渲染
- 應用層：Node.js + Express / Socket.io 後端，包含遊戲邏輯、狀態管理等
- 資料層：PostgreSQL 關聯式資料庫儲存產品和購物車項目
- Redis 用於 session 資料和即時排行榜
```

### 選項 B：電商網站
```
建立一個更全面的現代電商網站，具有以下高階需求：

1) 首頁包含 20 個範例產品清單（使用 emoji 模擬產品圖片）
2) 產品頁面包含產品描述、價格、數量、加入購物車按鈕和範例使用者評論
3) 購物車頁面包含待購買產品清單、總成本，以及數量更新和項目刪除等操作按鈕
```

（選用）
```
網頁應用程式應基於三層式架構，包括：
- React 前端用於渲染 UI
- Node.js 後端包含應用邏輯，如在購物車中新增和移除項目
- SQL 資料庫儲存產品和購物車項目
```

### 6.1 檢視 Kiro 提供的需求文件（requirements.md）

<img width="731" height="630" alt="image" src="https://github.com/user-attachments/assets/b024f8a0-5387-44a3-a9d8-b55adbf6362d" />

### 6.2 進入設計階段並檢視設計文件（design.md）

<img width="635" height="434" alt="image" src="https://github.com/user-attachments/assets/87efa607-f6d5-4113-9102-037855d1dc6b" />

### 6.3 開始實作計畫，檢視任務清單（tasks.md）

<img width="611" height="418" alt="image" src="https://github.com/user-attachments/assets/e2446220-7e17-4e67-a53c-f182cf0f11aa" />

### 6.4 點擊 ⚡ 開始任務

<img width="568" height="332" alt="image" src="https://github.com/user-attachments/assets/3a3f912d-fe8d-4e63-b7d1-5ff21de23e4e" />

## 🚀 練習 7 - 修改 mcp.json 檔案以新增 MCP 伺服器

在本工作坊中，我們將新增：
- **AWS Documentation MCP Server**：此 MCP 伺服器提供存取 AWS 文件、搜尋內容和取得建議的工具
- **AWS Diagram MCP Server**：此 MCP 伺服器使用 Python diagrams 套件 DSL 無縫建立圖表。此伺服器允許你使用 Python 程式碼生成 AWS 圖表、序列圖、流程圖和類別圖
- **AWS CDK MCP Server**：AWS Cloud Development Kit (CDK) 最佳實踐、基礎設施即程式碼模式和 CDK Nag 安全合規性的 MCP 伺服器

更多 AWS 提供的 MCP，請參考此[文件](https://awslabs.github.io/mcp/)。

```json
{
  "mcpServers": {
    "awslabs.aws-documentation-mcp-server": {
      "command": "uvx",
      "args": ["awslabs.aws-documentation-mcp-server@latest"],
      "env": {
        "FASTMCP_LOG_LEVEL": "ERROR",
        "AWS_DOCUMENTATION_PARTITION": "aws"
      },
      "disabled": false,
      "autoApprove": []
    },
    "awslabs.cdk-mcp-server": {
      "command": "uvx",
      "args": [
        "awslabs.cdk-mcp-server@latest"
      ],
      "env": {
        "FASTMCP_LOG_LEVEL": "ERROR"
      },
      "disabled": false,
      "autoApprove": [
        "GetAwsSolutionsConstructPattern"
      ]
    },
    "awslabs.aws-diagram-mcp-server": {
      "command": "uvx",
      "args": [
        "awslabs.aws-diagram-mcp-server"
      ],
      "env": {
        "FASTMCP_LOG_LEVEL": "ERROR"
      },
      "disabled": false,
      "autoApprove": [
        "list_icons",
        "list_icons",
        "generate_diagram",
        "get_diagram_examples",
        "list_icons"
      ]
    }
  }
}
```

## 🚀 練習 8 - 在 Kiro 中新增 Hooks

> **給初次使用者的提示**：Agent Hooks 是自動化工具，當 IDE 中發生特定事件時自動執行預定義的代理動作。透過 hooks，你可以消除手動請求例行任務的需要，並確保程式碼庫的一致性。

Agent Hooks 是強大的自動化工具，透過在 IDE 中發生特定事件時自動執行預定義的代理動作來簡化你的開發工作流程。使用 hooks，你無需手動請求例行任務，並確保程式碼庫的一致性。

### 8.1 點擊 AGENT HOOKS 上的「+」以新增 hooks

<img width="393" height="731" alt="image" src="https://github.com/user-attachments/assets/22af98c2-f7e8-470c-9cf6-ec695a711f30" />

### 8.2 使用自然語言描述 hook

我們希望 agent hooks 幫助我們監控 CDK 資源檔案的變更，並使用 AWS Diagram MCP Server 持續生成 AWS 服務圖表。

```
1) 分析修改的 CDK 檔案，並使用 Python diagrams 套件 DSL 生成或更新 AWS 服務架構圖
2) 解析 CDK 程式碼以識別 AWS 服務、它們的關係和資料流
3) 如果先前的圖表不存在，建立一個視覺化表示，顯示基礎設施元件、連接和依賴關係。包含 VPC、子網路和邏輯服務邊界的適當分組
4) 在建立新圖表前刪除先前的圖表。輸出可執行的 Python diagrams 程式碼以生成架構圖
```

hook 建立完成且 CDK 資源檔案發生變更後，你應該會看到類似以下範例的圖表：

<img width="1620" height="2106" alt="image" src="https://github.com/user-attachments/assets/0d9e81dc-0ffd-4837-b768-7a852290538c" />

#### 你可以從[這裡](https://github.com/awsdataarchitect/kiro-best-practices/tree/main/.kiro/steering)找到更多最佳實踐

## 🚀 練習 9 - 為 AWS 環境部署建立新的 Spec

### 選項 A：網頁射擊遊戲
```
我有一個網頁射擊應用程式需要部署到 AWS 雲端。建立一個全面的 AWS 架構，具有以下高階需求：
1) 必須使用 AWS 無伺服器服務，例如 CloudFront、S3 等
2) 遵循每個服務的配置最佳實踐
3) 偏好使用基礎設施即程式碼解決方案進行部署，例如 AWS CDK
4) 由於我們正在進行示範，請不要為遊戲新增任何新功能
```

### 選項 B：電商網站
```
我有一個電商網站需要部署到 AWS 雲端。建立一個全面的 AWS 架構，具有以下高階需求：
1) 前端使用 CloudFront + S3，後端使用 ALB + ECS Fargate，資料庫使用 RDS SQL Server
2) 遵循每個服務的配置最佳實踐
3) 偏好使用基礎設施即程式碼解決方案進行部署，例如 AWS CDK
4) 由於我們正在進行示範，請不要為應用程式新增任何新功能
```

## 🚀 練習 10 - 清理和資源管理

```
建立並執行清理程序：

- 記錄所有已部署的 AWS 資源
- 建立完整資源移除的清理腳本
- 驗證所有資源都已正確刪除
- 記錄任何需要備份的持久性資料
- 建立未來使用的重新部署程序
```
