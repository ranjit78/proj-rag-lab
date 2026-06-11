Designing an In-Database RAG Architecture with Azure SQL and Azure OpenAI
analyzes an enterprise-grade RAG pattern built for Adventure Works, leveraging Azure SQL Database and Azure OpenAI via Microsoft Foundry

## 🛠️ System Architecture Flow Diagram

[ User Question ]
       │
       ▼
 1. Generate Query Vector ─────────────────────────► [ Azure OpenAI ]
       │                                            (text-embedding-3-small)
       ▼                                                       │
 2. Vector Search (VECTOR_SEARCH / DiskANN)                    │ Returns Embedding
       │                                                       ▼
       ├─► [ dbo.ProductReview Table ] ◄───────────────────────┘
       │     (Retrieves Top N Semantic Reviews)
       ▼
 3. Format Context (FOR JSON PATH)
       │
       ▼
 4. Construct Augmented Prompt (System Message + JSON Context + Question)
       │
       ▼
 5. External REST Call (sp_invoke_external_rest_endpoint) ──► [ Azure OpenAI ]
       │                                                    (gpt-4.1-mini)
       ▼                                                       │
 6. Extract Grounded Answer ◄──────────────────────────────────┘
       │
       ▼
[ Application / User ]

