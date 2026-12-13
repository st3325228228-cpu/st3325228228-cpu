# Eff J | 徐杰甫

### Python · RAG · LLM Applications · AI Agent Engineering

以 Python 開發文件問答、資料處理與金融研究應用，關注檢索品質、工具整合與可維護的軟體架構。目前持續強化 AI Agent、後端服務、測試與部署能力。

[GitHub](https://github.com/st3325228228-cpu) · [所有專案](https://github.com/st3325228228-cpu?tab=repositories) · [Hugging Face](https://huggingface.co/stsfew) · Taiwan

## 精選作品 | Featured Projects

### [台股 AI Agent](https://github.com/st3325228228-cpu/taiwan-stock-agent-render)

唯讀股票研究工具：依問題進行規則式工具路由，彙整行情、技術面、基本面與新聞，再產生研究報告。

- Flask API、SQLite、yfinance、LLM API；提供不呼叫 LLM 的本地報告模式。
- 採用 Domain / Application / Infrastructure / API 分層，附離線測試與技術指標測試案例。
- 提供 Render 部署設定與效能基線文件；資料來源及限制見專案說明。

### [MultiRAG Studio Render](https://github.com/st3325228228-cpu/multirag-studio-render)

文件問答應用，支援 PDF / DOCX、ChromaDB、Groq API 與多種檢索策略；可選擇串接 Supabase 保存問答紀錄。

**技術：** Python、Streamlit、ChromaDB、Sentence Transformers、Groq、Supabase

### [Multi-Strategy RAG System](https://github.com/st3325228228-cpu/multi-strategy-rag-system)

PDF 文件問答實驗專案，結合 FAISS 語意搜尋、TF-IDF 關鍵字搜尋，提供多種檢索策略及來源片段。

**技術：** Python、Streamlit、FAISS、scikit-learn、Sentence Transformers、Groq  
[專案說明與線上展示](https://github.com/st3325228228-cpu/multi-strategy-rag-system#線上展示)

### [AI 資料處理中心](https://github.com/st3325228228-cpu/ai_data_processing_streamlit)

以模組化方式整合文件文字與表格提取、OCR、翻譯、資料清洗及互動式視覺化。

**技術：** Python、Streamlit、pandas、Plotly、Tesseract OCR

## 更多作品 | More Projects

| 專案 | 方向 |
| --- | --- |
| [MultiRAG Studio](https://github.com/st3325228228-cpu/multirag-studio) | ChromaDB 文件問答與檢索策略 |
| [Taiwan Stock Dashboard](https://github.com/st3325228228-cpu/taiwan-stock-dashboard) | 台股資料整合、技術指標與視覺化 |
| [TW Stock Radar](https://github.com/st3325228228-cpu/tw-stock-radar) | 技術分析、Google 試算表與 Excel 報表 |
| [Expense Tracker](https://github.com/st3325228228-cpu/expense-tracker) | Streamlit 收支管理、Google Sheets 與 PWA |
| [Monthly Expense Tracker](https://github.com/st3325228228-cpu/monthly-expense-sqlite) | CSV 收支記錄、預算管理與資料匯出 |
| [PChome Product Scraper](https://github.com/st3325228228-cpu/pchome-product-scraper) | 商品資料擷取、價格比較與圖表 |
| [MOMO Product Scraper](https://github.com/st3325228228-cpu/momo-product-scraper) | 商品搜尋、資料清洗與價格分析 |

## 技術方向 | Technical Focus

- **Python & Data：** pandas、NumPy、資料清洗、API / JSON、資料視覺化
- **RAG & LLM：** 文件切分、Embeddings、FAISS、ChromaDB、TF-IDF、混合檢索、LLM API
- **Applications：** Streamlit、Flask、SQLite、Google Sheets、Supabase、Git / GitHub
- **持續強化：** Tool Calling、Agent Workflow、FastAPI、PostgreSQL、Docker、自動化測試與 CI/CD

> Building practical Python and LLM applications, with a focus on reliable retrieval and maintainable systems.
