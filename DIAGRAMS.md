# 4.2 DESIGN

## 4.2.1 DATA FLOW DIAGRAM (DFD)

**Data Flow Diagram - PlaceDiscoverAgent: AI-Powered Business Discovery & Negotiation**

```mermaid
flowchart TB
    subgraph External["External Entity"]
        User((User))
    end
    
    subgraph Frontend["Frontend Layer"]
        Dashboard["Dashboard\n(HTML/CSS/JS)"]
    end
    
    subgraph Backend["Backend System (FastAPI)"]
        APIRoutes["API Routes\n(main.py)"]
        AgentGraph["LangGraph\nWorkflow Engine"]
    end
    
    subgraph Nodes["Agent Nodes"]
        Revisor["Revisor Node"]
        BestReviewed["Best Reviewed\nNode"]
        ReviewExtraction["Review Extraction\nNode"]
        AnalyzeReviews["Analyze Reviews\nNode"]
        NegotiationPath["Negotiation\nPath Node"]
        Strategy["Strategy Node"]
        HumanReview["Human Review\nNode (HITL)"]
        NegotiationMgr["Negotiation\nManager Node"]
    end
    
    subgraph ExternalAPIs["External APIs"]
        SerpStack["SerpStack API"]
        WebScrapingAI["WebScraping.AI"]
        GroqLLM["Groq LLM\n(Llama 3.3 70B)"]
        SMSMobileAPI["SMSMobileAPI"]
    end
    
    subgraph DataStore["Data Store"]
        MemorySaver["MemorySaver\n(Checkpoint)"]
    end
    
    User -->|"Natural Language\nQuery"| Dashboard
    Dashboard -->|"HTTP Request"| APIRoutes
    APIRoutes -->|"Start Agent"| AgentGraph
    AgentGraph -->|"Save State"| MemorySaver
    MemorySaver -->|"Load State"| AgentGraph
    
    AgentGraph --> Revisor
    Revisor -->|"Path A"| BestReviewed
    Revisor -->|"Path B"| NegotiationPath
    
    BestReviewed --> ReviewExtraction
    ReviewExtraction --> AnalyzeReviews
    AnalyzeReviews -->|"Recommendations"| APIRoutes
    
    NegotiationPath --> NegotiationMgr
    NegotiationMgr --> Strategy
    Strategy --> HumanReview
    HumanReview --> NegotiationMgr
    
    APIRoutes -->|"Search Query"| SerpStack
    SerpStack -->|"Business Results"| APIRoutes
    
    ReviewExtraction -->|"Scrape Request"| WebScrapingAI
    WebScrapingAI -->|"HTML Content"| ReviewExtraction
    
    Revisor -->|"Intent Analysis"| GroqLLM
    Strategy -->|"Draft Message"| GroqLLM
    AnalyzeReviews -->|"Review Analysis"| GroqLLM
    GroqLLM -->|"LLM Response"| AgentGraph
    
    HumanReview -->|"Send SMS"| SMSMobileAPI
    SMSMobileAPI -->|"SMS Status"| HumanReview
    
    APIRoutes -->|"SSE Stream"| Dashboard
    Dashboard -->|"Display Results"| User
    User -->|"Approval/Edit"| Dashboard
```

---

## 4.2.2 Class Diagram

**Class Diagram - PlaceDiscoverAgent: AI-Powered Business Discovery & Negotiation**

```mermaid
classDiagram
    class FastAPIApp {
        +app: FastAPI
        +search_endpoint(request)
        +start_agent(request)
        +approve_and_continue(request)
        +check_for_reply(thread_id)
        +send_chat_message(request)
    }
    
    class AgentState {
        +messages: list
        +city: str
        +place_type: str
        +user_intent: str
        +user_query: str
        +budget: float
        +serp_results: list
        +reviews: dict
        +human_approved: bool
        +route: str
        +negotiation_active: bool
        +negotiation_history: list
        +planned_message: str
        +recommendations: list
    }
    
    class StateGraph {
        +nodes: dict
        +edges: dict
        +add_node(name, func)
        +add_edge(from, to)
        +add_conditional_edges()
        +compile()
    }
    
    class MemorySaver {
        +checkpoints: dict
        +save(state)
        +load(thread_id)
    }
    
    class Settings {
        +groq_api_key: str
        +serp_api_key: str
        +webscraping_ai_api_key: str
        +smsmobileapi_key: str
        +messaging_provider: str
        +llm_model: str
    }
    
    class MessagingProvider {
        <<abstract>>
        +send_message(to, message)*
        +get_messages()*
    }
    
    class SMSMobileAPIProvider {
        +api_key: str
        +send_message(to, message)
        +get_messages()
    }
    
    class MessagingService {
        -_instance: MessagingProvider
        +get_provider()
        +send_message(to, message)
        +get_messages()
    }
    
    class SearchRequest {
        +city: str
        +place_type: PlaceType
        +query: str
        +user_preferences: str
    }
    
    class InitialQueryRequest {
        +user_query: str
    }
    
    class HumanApprovalRequest {
        +thread_id: str
        +approved: bool
        +edited_message: str
    }
    
    class ChatGroq {
        +model: str
        +temperature: float
        +api_key: str
        +invoke(messages)
        +with_structured_output(schema)
    }
    
    class Tools {
        +search_places(city, type, query)
        +fetch_reviews_webscraping_ai(query)
        +search_reviews(place_name, city)
    }
    
    FastAPIApp --> Settings : uses
    FastAPIApp --> StateGraph : creates
    FastAPIApp --> MessagingService : uses
    StateGraph --> AgentState : manages
    StateGraph --> MemorySaver : checkpoints
    MessagingService --> MessagingProvider : factory
    SMSMobileAPIProvider --|> MessagingProvider : implements
    FastAPIApp --> SearchRequest : receives
    FastAPIApp --> InitialQueryRequest : receives
    FastAPIApp --> HumanApprovalRequest : receives
    StateGraph --> ChatGroq : uses
    StateGraph --> Tools : invokes
```

---

## 4.2.3 Sequence Diagram

**Sequence Diagram - PlaceDiscoverAgent: Business Search & Negotiation Flow**

```mermaid
sequenceDiagram
    participant User
    participant Dashboard
    participant FastAPI
    participant LangGraph
    participant SerpStack
    participant WebScrapingAI
    participant GroqLLM
    participant SMSMobileAPI
    participant Shop

    User->>Dashboard: Enter Natural Language Query
    Dashboard->>FastAPI: POST /agent/start
    FastAPI->>GroqLLM: Parse Intent & Extract Params
    GroqLLM-->>FastAPI: {city, area, type, intent}
    FastAPI->>SerpStack: Search Local Businesses
    SerpStack-->>FastAPI: Business Results (10+ places)
    FastAPI-->>Dashboard: thread_id + parsed_params
    
    Dashboard->>FastAPI: GET /agent/stream (SSE)
    FastAPI->>LangGraph: Execute Workflow
    
    LangGraph->>GroqLLM: Revisor Node (Decide Path)
    GroqLLM-->>LangGraph: Path A (Best Reviewed)
    
    LangGraph->>LangGraph: Select Top 3 by Rating
    LangGraph->>WebScrapingAI: Fetch Reviews for Top 3
    WebScrapingAI-->>LangGraph: HTML Content
    LangGraph->>GroqLLM: Extract & Parse Reviews
    GroqLLM-->>LangGraph: Parsed Reviews
    LangGraph->>GroqLLM: Analyze & Pick Winner
    GroqLLM-->>LangGraph: Winner Selection
    
    LangGraph-->>FastAPI: SSE: Complete + Recommendations
    FastAPI-->>Dashboard: Display Results
    Dashboard-->>User: Show Best Place + All Options
    
    User->>Dashboard: Click "Negotiate" Button
    Dashboard->>FastAPI: POST /agent/negotiate/start
    FastAPI->>LangGraph: Path B (Negotiation)
    LangGraph->>GroqLLM: Strategy Node (Draft Message)
    GroqLLM-->>LangGraph: Draft SMS Message
    
    LangGraph-->>FastAPI: SSE: HITL Interrupt
    FastAPI-->>Dashboard: Show Approval Panel
    Dashboard-->>User: Review/Edit Message
    
    User->>Dashboard: Approve Message
    Dashboard->>FastAPI: POST /agent/approve
    FastAPI->>LangGraph: Resume with Approval
    LangGraph->>SMSMobileAPI: Send SMS to Shop
    SMSMobileAPI->>Shop: SMS Message
    SMSMobileAPI-->>LangGraph: Sent Confirmation
    
    LangGraph-->>FastAPI: SSE: Waiting for Reply
    FastAPI-->>Dashboard: Open Chat Interface
    
    loop Poll for Replies
        Dashboard->>FastAPI: GET /agent/check-reply
        FastAPI->>SMSMobileAPI: Get Received Messages
        SMSMobileAPI-->>FastAPI: New Messages
    end
    
    Shop->>SMSMobileAPI: Reply SMS
    SMSMobileAPI-->>FastAPI: Shop Reply
    FastAPI->>GroqLLM: Generate Counter-Offer
    GroqLLM-->>FastAPI: Suggested Response
    FastAPI-->>Dashboard: Show Reply + Suggestion
    Dashboard-->>User: Display Negotiation Chat
```

---

## 4.2.4 Activity Diagram

**Activity Diagram - PlaceDiscoverAgent: Complete User Journey**

```mermaid
flowchart TB
    Start((●))
    End((◉))
    
    Start --> A[User Enters Query]
    A --> B[LLM Parses Intent]
    B --> C[Search SerpStack API]
    C --> D{Results Found?}
    
    D -->|No| E[Display Error Message]
    E --> End
    
    D -->|Yes| F[Revisor Analyzes Query]
    F --> G{Negotiation Intent?}
    
    G -->|No - Path A| H[Sort by Rating]
    H --> I[Select Top 3 Candidates]
    I --> J[Fetch Reviews via WebScraping.AI]
    J --> K[LLM Analyzes Reviews]
    K --> L[Pick Winner]
    L --> M[Display Recommendation]
    M --> N{User Clicks Negotiate?}
    
    N -->|No| End
    N -->|Yes| O[Initialize Negotiation]
    
    G -->|Yes - Path B| O
    
    O --> P[Strategy Node Drafts Message]
    P --> Q[Show HITL Approval Panel]
    Q --> R{User Approves?}
    
    R -->|No| S[Abort Negotiation]
    S --> End
    
    R -->|Yes| T[Send SMS via SMSMobileAPI]
    T --> U[Open Chat Interface]
    U --> V[Poll for Shop Reply]
    V --> W{Reply Received?}
    
    W -->|No| V
    W -->|Yes| X[LLM Generates Counter-Offer]
    X --> Y[Display in Chat]
    Y --> Z{User Sends Reply?}
    
    Z -->|Yes| T
    Z -->|End Chat| AA{Deal Reached?}
    
    AA -->|Success| AB[Display Success Summary]
    AA -->|Failed| AC[Display Failed Summary]
    
    AB --> End
    AC --> End
```

---

## Summary of Design Components

| Diagram | Purpose | Key Components |
|---------|---------|----------------|
| **DFD** | Shows data flow between system components | User → Dashboard → FastAPI → LangGraph → External APIs |
| **Class Diagram** | Shows system structure and relationships | AgentState, StateGraph, MessagingService, Tools |
| **Sequence Diagram** | Shows interaction flow over time | Search → Analyze → Recommend → Negotiate → SMS |
| **Activity Diagram** | Shows workflow with decision points | Path A (Best Reviewed) vs Path B (Negotiation) |

---

**Last Updated:** January 2026
