# AI-Native 工程團隊搭建與轉型落地方案

## 一、 核心願景與團隊架構
**目標**：打破傳統的「產品-前端-後端-QA」孤島，建立圍繞「AI Agent」協作的敏捷組織。

- **組建「平台使能組」 (Platform Enablement Squad)**：成立一個橫向團隊，專門負責維護 AI 工具鏈（Cursor/Claude Code）、MCP 伺服器和基礎組件。
- **產品交付組重構**：每個交付組配備「AI 訓導員」，負責編寫高品質的 `SPEC.md` 和 `AGENTS.md`，引導 AI 生成程式碼，而工程師的角色從「寫程式碼」轉變為「審查程式碼和設計架構」。

## 二、 AI 優先的工作流與規範

### 1. 建立標準化的 AI 上下文
要求所有項目根目錄必須包含 `AGENTS.md`（或 `CLAUDE.md`）文件，作為 AI 的「入職手冊」。內容應包含：
- **技術棧**：明確使用的框架（如 Java Spring Boot / React）。
- **關鍵命令**：`npm run build`, `npm test`, `docker-compose up`。
- **程式碼風格**：命名規範、文件夾結構（如領域驅動設計的分層）。
- **常見陷阱**：哪些目錄不能編輯（如 `/generated`）、環境變數配置要求。

### 2. 推行「規範驅動開發」
採用「計劃模式」：要求 AI 在編寫程式碼前，先輸出技術設計方案、影響範圍文件和測試計劃，經工程師確認後方可實施，避免 AI 盲目生成程式碼導致技術債務。

### 3. 技術棧選擇策略
引導團隊優先選擇在 AI 訓練數據中高頻出現、文檔齊全且穩定的「 boring 」庫，以提高 AI 生成程式碼的準確率和可維護性。

## 三、 AI 工具鏈實施清單

### 1. 編碼階段工具
- **Cursor**：作為主力 IDE，利用其 `@codebase` 功能進行全倉庫索引的問答和重構。
- **Claude Code / Codex CLI**：用於複雜的終端任務、批量重構和 Git 操作，處理 IDE 難以覆蓋的場景。

### 2. 構建與編排框架
- **MCP**：搭建內部的 MCP 伺服器，將 GitLab/GitHub、Jira、內部文檔、資料庫 schema 以標準協議開放給所有 AI Agent 調用。
- **LangGraph / LangChain**：用於編排複雜的、多步驟的 Agent 任務，確保狀態管理可控。

### 3. 測試與安全
- **Promptfoo**：對所有用於程式碼生成的 Prompt 進行回歸測試和安全防護（防止提示詞注入）。
- **安全審查**：在 CI/CD 流程中集成針對 AI 生成程式碼的安全掃描，重點關注硬編碼密鑰和注入漏洞。

## 四、 公司級 AI Agent 系統構建

### 1. 開發輔助 Agent
- **程式碼審查 Agent**：接入 Merge Request 流程，基於歷史程式碼規範自動審查 AI 生成程式碼的品質。
- **文檔 Agent**：監控程式碼變更，自動更新相應的技術文檔和 CHANGELOG。

### 2. 測試 Agent
- **單元測試生成**：針對新功能自動補全單元測試和集成測試用例。
- **端到端測試維護**：利用 AI 修復因 UI 變動而失效的自動化測試腳本。

### 3. 安全巡檢 Agent
- 定時掃描生產環境依賴庫的 CVE 漏洞，並自動發起 Merge Request 進行版本升級。

## 五、 內部 RAG 知識系統與 Copilot 框架

### 1. 構建企業知識庫
- **數據源接入**：利用 LangChain 或 LlamaIndex 連接 Confluence、Jira、Notion 和遺留的 API 文檔。
- **向量資料庫**：選擇 Pinecone 或開源方案（如 Milvus），將內部設計文檔、事故復盤報告進行向量化存儲。

### 2. 企業內部 AI Copilot
- **研發問答機器人**：通過 Slack/Teams 機器人接入，允許工程師提問如「如何調用支付網關？」，系統從向量庫檢索答案並給出程式碼示例。
- **架構評審 Copilot**：在架構設計評審時，自動檢索過往類似項目的坑點和最佳實踐，輔助架構師決策。

## 六、 全流程 AI 集成與人員轉型

### 1. 軟體全生命週期集成
- **需求階段**：利用 AI 分析 PRD 的完整性，生成初步的技術任務拆解。
- **開發階段**：實施上述工具鏈，目標是讓 AI 承擔 40%-60% 的程式碼生成任務。
- **運維階段**：利用 AI 分析日誌和監控指標，初步定位線上故障根因。

### 2. 團隊技能重塑
- **Prompt 工程訓練**：組織內部工作坊，教會工程師如何編寫高品質的 Prompt（包括 Vibe Coding 技巧），以及如何調試 AI 輸出。
- **設立「AI 大使」**：在每個部門培養種子選手，負責解答工具使用問題並收集反饋。
- **調整招聘與考核標準**：面試中增加「AI 輔助編程」場景題，考核候選人在 AI 輔助下解決複雜問題的能力；績效考核中加入「AI 輸出品質把關」和「工具鏈優化貢獻」的指標。

---

## 七、 AI 優先的工作流與技術架構全景圖

為直觀展示從開發、編排、知識檢索到安全防護的全鏈路技術棧，以下以文字形式描述各核心流程所採用的關鍵工具及其相互關係。

### 分層工具鏈描述
- **開發流程（IDE層）**：主要工具包括 **Cursor**、**Claude Code** 和 **GitHub Copilot**。Cursor 作為主力 IDE，Claude Code 用於終端任務，GitHub Copilot 提供程式碼補全。它們之間相互協作，共同支援開發者。
- **編排與框架（Agent層）**：核心工具為 **LangGraph**、**LangChain** 和 **MCP Servers**。LangGraph 用於編排複雜工作流，LangChain 提供基礎的 Agent 構建能力，MCP Servers 則作為統一協議層對接內部系統。
- **知識庫（RAG層）**：主要採用 **Pinecone** 和 **Milvus** 向量資料庫，用於存儲和檢索內部知識。
- **安全與測試**：**Promptfoo** 用於 LLM 應用的紅隊測試和評估。

### 工具之間的典型交互流程
- Claude Code 和 GitHub Copilot 輸出的結果會流向 Agent 層的 LangGraph 和 LangChain，用於進一步處理。
- LangChain 和 MCP Servers 需要從知識庫（Pinecone/Milvus）中檢索信息。
- Promptfoo 對 IDE 層工具生成的 Prompt 進行安全測試，確保輸出的安全性和合規性。

此架構確保了開發流程的各個階段都有對應的 AI 工具支援，同時通過統一的知識庫和安全測試層保障了品質和一致性。

---

## 八、 核心工具清單、官方文檔與快速起步指南

以下是方案中涉及的核心工具，包含官網地址和最基本的起步設定示例。

### 1. Cursor
*   **官方文檔**： [https://docs.cursor.com/](https://docs.cursor.com/) 
*   **核心用途**： AI 原生 IDE，集成了 Chat 和 Composer 功能。
*   **快速起步設定**：
    1.  **安裝**：官網下載安裝包。
    2.  **配置 Rules (全局規則)**：設定路徑：`Cursor Settings` > `General` > `Rules for AI`。在此輸入團隊編碼規範，例如："始終使用 React 函數組件，遵循 TypeScript 嚴格模式，所有 props 需要定義 interface。" 
    3.  **使用 @ 符號**：在 Chat 中輸入 `@Docs` 可添加官方技術文檔作為上下文，例如輸入 `@Docs Next.js App Router` 以獲取最新路由信息。

### 2. Claude Code
*   **官方文檔**： [https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview) 
*   **核心用途**： 終端裡的 AI 代理，擅長批量重構、Git 操作。
*   **快速起步設定**：
    1.  **安裝**： `npm install -g @anthropic-ai/claude-code` 
    2.  **認證**：設置環境變數 `export ANTHROPIC_API_KEY="your-api-key"` 
    3.  **初始化項目**：
        ```bash
        cd your-project
        claude
        # 首次運行會在項目根目錄生成 CLAUDE.md 文件，用於記錄項目特定的指令和規範
        ```
    4.  **常用命令**： `claude "重構這個文件中的函數，使用更清晰的名稱"` 或 `claude -p "解釋一下這個 git 提交歷史"` 

### 3. GitHub Copilot
*   **官方文檔**： [https://docs.github.com/en/copilot](https://docs.github.com/en/copilot) 
*   **核心用途**： IDE 內的程式碼補全和 Chat。
*   **快速起步設定**：
    1.  **安裝**：在 VS Code 擴展市場搜索 "GitHub Copilot" 並安裝。
    2.  **認證**：使用 GitHub 帳號登錄。
    3.  **使用 Slash Commands**：在 Chat 中輸入 `/doc` 為選中程式碼生成文檔；輸入 `/explain` 解釋程式碼；輸入 `/tests` 生成單元測試。
    4.  **工作區感知**：在 Chat 中使用 `@workspace` 提問，例如 `@workspace 哪裡定義了數據庫連接？` 

### 4. LangChain
*   **官方文檔 (JavaScript/TypeScript)**： [https://js.langchain.com/docs/introduction/](https://js.langchain.com/docs/introduction/) 
*   **核心用途**： 構建 RAG 應用、調用鏈和基礎 Agent。
*   **快速起步設定 (Node.js)**：
    1.  **安裝**： `npm install langchain @langchain/core` 
    2.  **基礎示例 (調用工具)**：
        ```javascript
        import { ChatAnthropic } from "@langchain/anthropic";
        import { createReactAgent } from "@langchain/langgraph/prebuilt";
        import { tool } from "@langchain/core/tools";
        import { z } from "zod";

        const getWeather = tool(async ({ city }) => `It's sunny in ${city}!`, {
          name: "get_weather",
          schema: z.object({ city: z.string() }),
        });

        const agent = createReactAgent({
          llm: new ChatAnthropic({ model: "claude-3-5-sonnet-20241022" }),
          tools: [getWeather],
        });

        const result = await agent.invoke({ messages: [{ role: "user", content: "What's the weather in Tokyo?" }] });
        console.log(result.messages[result.messages.length - 1].content);
        ```

### 5. LangGraph
*   **官方文檔 (Python)**： [https://langchain-ai.github.io/langgraph/](https://langchain-ai.github.io/langgraph/) 
*   **核心用途**： 編排複雜的、多代理的、有循環和狀態的工作流。
*   **快速起步設定 (Python)**：
    1.  **安裝**： `pip install langgraph` 
    2.  **基礎示例 (帶記憶的Agent)**：
        ```python
        from langgraph.graph import StateGraph, MessagesState
        from langgraph.checkpoint.memory import MemorySaver
        from langchain_anthropic import ChatAnthropic

        # 定義狀態
        workflow = StateGraph(state_schema=MessagesState)
        
        # 添加節點
        model = ChatAnthropic(model="claude-3-5-sonnet-20241022")
        workflow.add_node("agent", lambda state: {"messages": model.invoke(state["messages"])})
        
        # 設置入口和邊
        workflow.set_entry_point("agent")
        
        # 添加記憶 (Memory)
        memory = MemorySaver()
        app = workflow.compile(checkpointer=memory)
        
        # 運行
        config = {"configurable": {"thread_id": "abc123"}}
        result = app.invoke({"messages": [{"role": "user", "content": "Hi, remember my name is Tom."}]}, config)
        ```

### 6. Pinecone
*   **官方文檔**： [https://docs.pinecone.io/](https://docs.pinecone.io/) 
*   **核心用途**： 託管向量數據庫，存儲知識庫 Embedding。
*   **快速起步設定**：
    1.  **註冊帳號**：獲取 API Key。
    2.  **安裝 SDK**： `pip install pinecone` 
    3.  **創建索引並 Upsert 數據**：
        ```python
        from pinecone import Pinecone, ServerlessSpec
        
        pc = Pinecone(api_key="YOUR_API_KEY")
        
        # 創建索引 (若不存在)
        if "quickstart" not in pc.list_indexes().names():
            pc.create_index(
                name="quickstart",
                dimension=1536, # 假設使用 text-embedding-3-small 模型
                metric="cosine",
                spec=ServerlessSpec(cloud="aws", region="us-east-1")
            )
        
        index = pc.Index("quickstart")
        
        # 準備數據 (vectors 需要由 LLM 生成)
        vectors = [{"id": "vec1", "values": [0.1]*1536, "metadata": {"text": "This is a document about AI."}}]
        index.upsert(vectors=vectors)
        ```

### 7. Milvus
*   **官方文檔 (中文)**： [https://milvus.io/docs/zh](https://milvus.io/docs/zh) 
*   **核心用途**： 開源向量數據庫，適用於本地部署或自託管。
*   **快速起步設定 (Docker)**：
    1.  **啟動 Milvus**：
        ```bash
        # 下載 docker-compose 文件
        wget https://github.com/milvus-io/milvus/releases/download/v2.4.0/milvus-standalone-docker-compose.yml -O docker-compose.yml
        # 啟動
        sudo docker-compose up -d
        ```
    2.  **安裝 PyMilvus**： `pip install pymilvus`
    3.  **連接並創建集合**：
        ```python
        from pymilvus import connections, Collection, FieldSchema, CollectionSchema, DataType
        
        connections.connect("default", host="localhost", port="19530")
        
        fields = [
            FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
            FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=768)
        ]
        schema = CollectionSchema(fields)
        collection = Collection(name="book", schema=schema)
        ```

### 8. Promptfoo
*   **官方文檔**： [https://www.promptfoo.dev/docs/intro/](https://www.promptfoo.dev/docs/intro/) 
*   **核心用途**： LLM 應用的紅隊測試和評估。
*   **快速起步設定**：
    1.  **安裝**： `npm install -g promptfoo` 
    2.  **初始化一個紅隊測試項目**：
        ```bash
        npx promptfoo@latest redteam setup
        ```
        此命令會啟動一個 Web UI，引導你填寫目標應用的 URL 或模型名稱，並選擇要測試的漏洞類型（如提示詞注入、越獄等）。
    3.  **運行測試**：
        ```bash
        npx promptfoo@latest redteam run
        ```
        它會生成一系列攻擊載荷並測試目標應用，最後生成一個包含漏洞報告的 HTML 文件。

---

## 參考資料

| 參考資料 | 核心價值 |
| :--- | :--- |
| **Navan - AI Transformation Lead JD**  | 提供了類似崗位的職責描述，強調「跨職能賦能」和「工作流重構」，可作為崗位職責說明的藍本。 |
| **The Modern AI Developer Stack (GitHub)**  | 一份非常全面的工具清單，涵蓋 IDE、CLI、Agent 框架、測試工具等，是搭建技術選型時的最佳參考目錄。 |
| **Awesome AI Coding Techniques (GitHub)**  | 包含大量經過實踐檢驗的 AI 編碼技巧，特別是關於 `AGENTS.md` 設置、計劃模式、規範驅動開發的具體操作方法。 |
| **Integrating AI into SDLC (Fractal Analytics)**  | 提供了一個三階段的演進路線圖（從基礎工具到 Agent 目錄再到自主化），非常適合用於制定長期轉型規劃。 |
| **Microsoft RAG Documentation**  | 深入解釋了 RAG 的工作原理、數據源接入方式和企業級安全考量，對構建內部知識系統有重要參考價值。 |
| **How AI is redesigning rules for engineering teams**  | 討論了 AI 時代下工程團隊的招聘、面試、培訓和文化轉變，為「人員重組和技能提升」這一要求提供了理論支持。 |
| **Agentic AI Review Paper (MDPI)**  | 提供了 Agentic AI 的學術定義和架構分類，有助於在技術方案評審時提升方案的理論高度和說服力。 |
