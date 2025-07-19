# Executive Summary

The Long-Term Memory MCP (Model Context Protocol) Server enables LLMs to store and retrieve decision rationales across sessions, creating persistent memory for agentic AI workflows. This system allows Claude Code and other MCP clients to learn from past decisions, understand historical context, and make more informed choices based on previous experiences.

## Problem Statement

Current LLM interactions lack persistent memory, causing:

- **Context Loss**: Each session starts fresh, losing valuable decision history

- **Repeated Mistakes**: No learning from past failures or successes

- **Inefficient Decision Making**: Cannot leverage patterns from similar previous situations

- **Poor Code Continuity**: Difficult to understand why past architectural decisions were made

## Solution Overview

A specialized MCP server that:

1. **Captures Decision Context**: Stores the situation, rationale, and git context when decisions are made

1. **Enables Semantic Retrieval**: Uses vector similarity to find relevant past decisions

1. **Tracks Implementation**: Links decisions to specific git commits for traceability

1. **Learns from Outcomes**: Records whether decisions worked and lessons learned

## System Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Environment"
        CC[Claude Code]
        CM[claude.md<br/>User Preferences]
        GR[Git Repository]
    end

    subgraph "MCP Server"
        MS[Memory MCP Server]
        API[MCP Tool Interface]
        PL[Preference Loader]
        GI[Git Integration]
    end

    subgraph "Storage Layer"
        VDB[(ChromaDB<br/>Vector Store)]
        META[(Metadata<br/>SQLite)]
    end

    subgraph "External Context"
        GH[Git History]
        FS[File System]
    end

    CC <--> API
    MS --> PL
    PL --> CM
    MS --> GI
    GI --> GR
    MS --> VDB
    MS --> META
    GI --> GH
    MS --> FS

    style CC fill:#e1f5fe
    style MS fill:#f3e5f5
    style VDB fill:#e8f5e8
    style META fill:#e8f5e8

```

### Component Architecture

```mermaid
graph LR
    subgraph "MCP Server Core"
        direction TB
        TH[Tool Handler]
        DM[Decision Manager]
        SM[Search Manager]
        OM[Outcome Manager]
    end

    subgraph "Data Layer"
        direction TB
        VE[Vector Embeddings]
        MD[Metadata Store]
        GC[Git Context]
    end

    subgraph "Integration Layer"
        direction TB
        GP[Git Parser]
        PP[Preference Parser]
        EM[Embedding Model]
    end

    TH --> DM
    TH --> SM
    TH --> OM

    DM --> VE
    DM --> MD
    DM --> GC

    SM --> VE
    OM --> MD

    GP --> GC
    PP --> DM
    EM --> VE

    style TH fill:#ffeb3b
    style DM fill:#4caf50
    style SM fill:#2196f3
    style OM fill:#ff9800

```

## Data Flow Architecture

### Decision Storage Flow

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant MS as MCP Server
    participant GI as Git Integration
    participant VDB as ChromaDB
    participant MD as Metadata

    CC->>MS: store_decision(context, decision, rationale)
    MS->>GI: get_current_git_context()
    GI->>MS: {commit_hash, branch, timestamp}
    MS->>VDB: embed_and_store(decision_text)
    MS->>MD: store_metadata(git_context, tags, etc)
    MS->>CC: decision_id

    Note over CC: Implements decision in code

    CC->>MS: update_decision_outcome(id, commit, outcome)
    MS->>MD: update_implementation_details()
    MS->>CC: success_confirmation

```

### Decision Retrieval Flow

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant MS as MCP Server
    participant VDB as ChromaDB
    participant MD as Metadata

    CC->>MS: recall_similar_decisions(current_context)
    MS->>VDB: vector_search(embedded_context)
    VDB->>MS: similar_decision_ids + similarity_scores
    MS->>MD: get_metadata(decision_ids)
    MD->>MS: full_decision_details
    MS->>CC: ranked_similar_decisions

    Note over CC: Uses past context to inform current decision

```

## Core Components

### 1. MCP Tool Interface

**Purpose**: Provides standardized tools for Claude Code to interact with memory system

**Key Tools**:

- `store_decision`: Capture new decisions with context

- `recall_similar_decisions`: Find relevant past decisions

- `update_decision_outcome`: Record implementation results

- `search_decisions`: Keyword-based decision search

- `get_pending_decisions`: Find unimplemented decisions

### 2. Vector Storage (ChromaDB)

**Purpose**: Semantic search and similarity matching of decision contexts

**Configuration**:

```python
collection = client.get_or_create_collection(
    name="decisions",
    embedding_function=default_ef,  # Uses sentence transformers
    metadata={"hnsw:space": "cosine"}
)

```

**Document Structure**:

```json
{
  "document": "Context: API performance issue\\nDecision: Implement connection pooling\\nRationale: Connection overhead was bottleneck...",
  "metadata": {
    "decision_id": "decision_20250115_102847",
    "project": "user_service",
    "decision_type": "performance",
    "commit_hash": "abc123def",
    "confidence": 4,
    "timestamp": "2025-01-15T10:28:47Z"
  }
}

```

### 3. Git Integration

**Purpose**: Capture code context and link decisions to specific commits

**Capabilities**:

- Current commit hash and branch detection

- File change tracking

- Implementation commit linking

- Rollback context preservation

### 4. Preference Management

**Purpose**: Load user workflow preferences from [claude.md](http://claude.md/)

**Configuration Options**:

```markdown
## Memory Preferences
- Commit style: atomic|incremental
- Store decisions: auto|manual|prompt
- Git tracking: enabled|disabled
- Decision granularity: major_only|all_decisions

```

## Data Models

### Decision Record

```python
from typing import Optional, List, Literal
from dataclasses import dataclass
from datetime import datetime

@dataclass
class DecisionRecord:
    # Identifiers
    decision_id: str
    timestamp: str

    # Decision Content
    context: str              # Situation that required decision
    decision: str             # What was decided
    rationale: str            # Why this approach was chosen
    alternatives: Optional[List[str]] = None  # Other options considered

    # Classification
    project: str = "default"
    decision_type: str = "general"  # architecture, debugging, performance, etc.
    confidence: int = 3       # 1-5 scale
    tags: List[str] = None

    # Git Context
    decision_commit: Optional[str] = None    # Commit when decision was made
    branch: Optional[str] = None
    implementation_commit: Optional[str] = None  # Commit that implemented decision
    files_involved: Optional[List[str]] = None

    # Outcomes
    status: Literal['planned', 'implementing', 'completed', 'rolled_back'] = 'planned'
    outcome: Optional[str] = None
    success_rating: Optional[int] = None     # 1-5 scale
    lessons_learned: Optional[str] = None

    # Rollback Info
    rollback_commit: Optional[str] = None
    rollback_reason: Optional[str] = None

    def to_metadata_dict(self) -> dict:
        """Convert to ChromaDB metadata format"""
        return {
            "decision_id": self.decision_id,
            "timestamp": self.timestamp,
            "project": self.project,
            "decision_type": self.decision_type,
            "confidence": self.confidence,
            "tags": json.dumps(self.tags or []),
            "decision_commit": self.decision_commit,
            "branch": self.branch,
            "implementation_commit": self.implementation_commit,
            "status": self.status,
            "success_rating": self.success_rating,
            "rollback_commit": self.rollback_commit
        }

    def to_document_text(self) -> str:
        """Convert to text for vector embedding"""
        return f"""
        Context: {self.context}
        Decision: {self.decision}
        Rationale: {self.rationale}
        Project: {self.project}
        Type: {self.decision_type}
        Tags: {', '.join(self.tags or [])}
        """

@dataclass
class SearchQuery:
    context: str              # Current situation
    filters: Optional[dict] = None  # project, decision_type, timeframe, etc.
    limit: int = 5
    include_outcomes: bool = True

    def build_where_clause(self) -> Optional[dict]:
        """Build ChromaDB where clause from filters"""
        if not self.filters:
            return None

        where = {}
        if "project" in self.filters:
            where["project"] = self.filters["project"]
        if "decision_type" in self.filters:
            where["decision_type"] = self.filters["decision_type"]
        if "success_rating" in self.filters:
            where["success_rating"] = self.filters["success_rating"]

        return where if where else None

```

## Integration Points

### Claude Code Integration

1. **System Prompt Enhancement**: Include memory system usage patterns

1. **Decision Recognition**: Identify when decisions are being made

1. **Atomic Commit Workflow**: Encourage single-commit implementations

1. **Outcome Tracking**: Update decisions with implementation results

### Git Workflow Integration

```shell
# Decision Point
git log --oneline -1  # Capture current state

# Implementation
git commit -m "Implement API connection pooling

Decision: decision_20250115_102847
Context: Resolve 2s response times in user service
Rationale: Based on successful fix in web_api (60% latency reduction)"

# Outcome Update
# MCP server automatically links commit to decision

```

## Deployment Architecture

### Development Environment

```plain text
project/
├── claude.md                 # User preferences
├── .memory/                  # Memory system data
│   ├── chromadb/            # Vector database
│   └── metadata.db          # SQLite metadata
├── memory_mcp_server.py     # MCP server implementation
└── src/                     # Application code

```

### Production Considerations

- **Data Persistence**: ChromaDB persistent client for data durability

- **Backup Strategy**: Regular exports of decision data

- **Privacy**: Local-only storage, no external API calls

- **Performance**: Embedding caching for frequently accessed decisions

- **Scalability**: Collection partitioning by project/timeframe

## Security & Privacy

### Data Protection

- **Local Storage**: All data remains on user's machine

- **No External APIs**: Embeddings generated locally

- **Git Integration**: Only reads public git information

- **Selective Storage**: User controls what decisions get stored

### Access Control

- **File-based Security**: Relies on file system permissions

- **No Authentication**: Single-user system design

- **Audit Trail**: All decision modifications logged with timestamps

## Performance Characteristics

### Expected Scale

- **Personal Use**: 100-1000 decisions per year

- **Storage**: ~50MB for 1000 decisions with embeddings

- **Query Time**: <100ms for similarity search

- **Embedding Time**: <50ms per decision

### Optimization Strategies

- **Lazy Loading**: Load embeddings only when needed

- **Metadata Indexing**: Fast filtering before vector search

- **Collection Partitioning**: Separate collections by project

- **Embedding Caching**: Cache frequent query embeddings

## Implementation Plan

### Phase 1: Core MVP

1. Basic ChromaDB integration

1. Essential MCP tools (store, recall, update)

1. Git context capture

1. Simple preference loading

### Phase 2: Enhanced Features

1. Advanced search and filtering

1. Decision pattern analysis