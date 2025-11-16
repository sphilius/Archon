# CLAUDE.md - Archon Project Guide

**Last Updated:** 2025-11-16
**Current Version:** V6 - Tool Library and MCP Integration
**License:** MIT

---

## Project Overview

**Archon** is the world's first "Agenteer" - an AI agent designed to autonomously build, refine, and optimize other AI agents. It serves as both a practical development tool and an educational framework demonstrating the evolution of agentic systems.

### Purpose
Archon demonstrates three key principles in modern AI development:
1. **Agentic Reasoning**: Planning, iterative feedback, and self-evaluation overcome limitations of reactive systems
2. **Domain Knowledge Integration**: Seamless embedding of frameworks like Pydantic AI through RAG
3. **Scalable Architecture**: Modular design supporting maintainability, cost optimization, and ethical AI practices

### Target Users
- AI/ML developers building agent-based applications
- Teams exploring agentic workflows and multi-agent systems
- Developers learning Pydantic AI and LangGraph
- Contributors building the agent ecosystem

---

## Architecture Overview

### High-Level System Design

Archon uses a **multi-agent LangGraph workflow** with specialized agents working together:

```
User Request → Reasoner (Scope Definition) → Advisor (Component Recommendation)
→ Primary Coder (Initial Agent) → User Feedback Loop
→ [Refine Request] → 3 Parallel Refiners (Prompt/Tools/Agent)
→ Primary Coder (Integration) → Iteration → Final Agent Code
```

### Key Components

#### 1. **Reasoner Agent** (`archon/archon_graph.py`)
- Uses advanced reasoning models (o3-mini, R1, QwQ)
- Creates detailed scope documents for new agents
- Identifies relevant documentation pages
- Provides architectural guidance

#### 2. **Advisor Agent** (`archon/advisor_agent.py`) - NEW in V6
- Analyzes user requirements
- Recommends prebuilt components from agent-resources library
- Provides starting points using examples, tools, and MCP servers
- Reduces development time and hallucinations

#### 3. **Primary Coding Agent** (`archon/pydantic_ai_coder.py`)
- Generates complete agent implementations
- Uses RAG with Pydantic AI documentation
- Creates production-ready code across multiple files
- Integrates feedback from refiners and users

#### 4. **Three Specialized Refiner Agents** (`archon/refiner_agents/`)
- **Prompt Refiner**: Optimizes system prompts for clarity and effectiveness
- **Tools Refiner**: Validates and optimizes tools and MCP configurations
- **Agent Refiner**: Enhances agent configuration and dependencies

#### 5. **RAG System** (`archon/agent_tools.py`)
- Vector database (Supabase) with Pydantic AI documentation
- Semantic search for relevant context
- Full page retrieval and listing capabilities

#### 6. **MCP Integration** (`mcp/mcp_server.py`)
- FastMCP server for AI IDEs (Windsurf, Cursor, Cline, Roo Code)
- Two tools: `create_thread`, `run_agent`
- Communicates with graph service via HTTP
- Logs to `workbench/logs.txt`

---

## Project Structure

```
/home/user/Archon/
├── archon/                          # Core agent implementation
│   ├── archon_graph.py              # LangGraph workflow orchestration
│   ├── pydantic_ai_coder.py         # Primary coding agent
│   ├── advisor_agent.py             # Component recommendation (V6)
│   ├── agent_prompts.py             # System prompts for all agents
│   ├── agent_tools.py               # RAG and utility tools
│   ├── crawl_pydantic_ai_docs.py    # Documentation crawler
│   └── refiner_agents/              # Specialized refiners
│       ├── prompt_refiner_agent.py
│       ├── tools_refiner_agent.py
│       └── agent_refiner_agent.py
│
├── agent-resources/                 # Prebuilt components (V6)
│   ├── examples/                    # Complete agent templates
│   │   ├── pydantic_mcp_agent.py
│   │   ├── pydantic_github_agent.py
│   │   └── pydantic_web_search_agent.py
│   ├── tools/                       # Reusable tool functions
│   │   ├── web_search.py
│   │   ├── get_github_file.py
│   │   ├── get_github_file_structure.py
│   │   └── get_github_repo_info.py
│   └── mcps/                        # MCP server configurations
│       ├── brave_search.json
│       ├── github.json
│       ├── file_system.json
│       └── [12 total MCP configs]
│
├── streamlit_pages/                 # UI components
│   ├── intro.py                     # Setup guide
│   ├── chat.py                      # Main chat interface
│   ├── environment.py               # API key configuration
│   ├── database.py                  # Supabase setup
│   ├── documentation.py             # Doc crawler controls
│   ├── agent_service.py             # Service management
│   ├── mcp.py                       # MCP configuration
│   └── future_enhancements.py       # Roadmap documentation
│
├── mcp/                             # MCP server for AI IDEs
│   ├── mcp_server.py                # FastMCP server implementation
│   └── Dockerfile                   # MCP container definition
│
├── utils/                           # Shared utilities
│   ├── utils.py                     # Environment, logging, clients
│   └── site_pages.sql               # Database schema
│
├── iterations/                      # Version history (V1-V6)
│   ├── v1-single-agent/             # Basic RAG agent
│   ├── v2-agentic-workflow/         # LangGraph introduction
│   ├── v3-mcp-support/              # AI IDE integration
│   ├── v4-streamlit-ui-overhaul/    # Docker + comprehensive UI
│   ├── v5-parallel-specialized-agents/  # Refiner agents
│   └── v6-tool-library-integration/ # Component reuse (CURRENT)
│
├── workbench/                       # Runtime files (gitignored)
│   ├── env_vars.json                # Environment configuration
│   ├── logs.txt                     # Application logs
│   └── scope.md                     # Current agent scope
│
├── graph_service.py                 # FastAPI service (port 8100)
├── streamlit_ui.py                  # Main UI entry point (port 8501)
├── run_docker.py                    # Docker orchestration script
├── Dockerfile                       # Main container definition
└── requirements.txt                 # Python dependencies (177 packages)
```

---

## Key Technologies

### Core Frameworks
- **Pydantic AI** (v0.0.22): Type-safe agent framework
- **LangGraph** (v0.2.69): Workflow orchestration and state management
- **Supabase**: Vector database with pgvector extension
- **Streamlit** (v1.41.1): Web-based user interface

### AI/ML
- **OpenAI/Anthropic/OpenRouter**: LLM providers
- **Ollama**: Local LLM support
- **OpenAI Embeddings**: For vector similarity search
- **Logfire** (v3.1.0): Observability and monitoring

### Supporting Libraries
- **FastAPI** (v0.115.8): Graph service API
- **Crawl4AI** (v0.4.247): Documentation crawler
- **MCP** (v1.2.1): Model Context Protocol integration

---

## Development Workflow

### How Archon Creates an Agent

1. **User Input**: User describes the desired agent in natural language
2. **Scope Definition**: Reasoner creates a detailed scope document (saved to `workbench/scope.md`)
3. **Component Recommendation**: Advisor suggests relevant prebuilt tools, examples, and MCP servers
4. **Initial Generation**: Primary coder generates the agent incorporating recommended components
5. **User Feedback Loop**: User can either:
   - Provide specific feedback for targeted changes
   - Request autonomous "refinement" by specialized agents
6. **Parallel Refinement** (if "refine" requested): Three specialists work simultaneously
   - Prompt Refiner optimizes system prompts
   - Tools Refiner validates and enhances tools/MCP configs
   - Agent Refiner improves configuration and dependencies
7. **Integration**: Primary coder incorporates all refinements
8. **Iteration**: Steps 5-7 repeat until user is satisfied
9. **Finalization**: Complete agent code with execution instructions

### Generated Agent Structure

When Archon creates an agent, it produces:
```
agent.py               # Main agent definition and logic
agent_tools.py         # All tool implementations
agent_prompts.py       # System and task prompts
.env.example           # Required environment variables
requirements.txt       # Python dependencies
```

---

## Environment Configuration

### Environment Variables

All configuration is stored in `workbench/env_vars.json` (auto-created, gitignored):

```json
{
  "current_profile": "default",
  "profiles": {
    "default": {
      "LLM_PROVIDER": "OpenAI|Anthropic|OpenRouter|Ollama",
      "BASE_URL": "https://api.openai.com/v1",
      "LLM_API_KEY": "your-api-key",
      "PRIMARY_MODEL": "gpt-4o-mini",
      "REASONER_PROVIDER": "OpenAI",
      "REASONER_MODEL": "o3-mini",
      "EMBEDDING_PROVIDER": "OpenAI",
      "EMBEDDING_MODEL": "text-embedding-3-small",
      "SUPABASE_URL": "your-supabase-url",
      "SUPABASE_KEY": "your-supabase-key"
    }
  }
}
```

### Supported LLM Providers
- **OpenAI**: Full support including streaming
- **Anthropic**: Supported (streaming disabled in current version)
- **OpenRouter**: Supported (streaming disabled in current version)
- **Ollama**: Local models supported

---

## Database Schema

Supabase vector database using pgvector:

```sql
CREATE TABLE site_pages (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    url TEXT,
    chunk_number INTEGER,
    title TEXT,
    summary TEXT,
    content TEXT,
    metadata JSONB,
    embedding VECTOR(1536)  -- Dimension varies by embedding model
);

-- Enable vector similarity search
CREATE INDEX ON site_pages USING ivfflat (embedding vector_cosine_ops);
```

---

## Component Library (V6 Innovation)

### Examples (`agent-resources/examples/`)
Complete agent templates demonstrating best practices:
- **pydantic_github_agent.py**: GitHub repository interaction
- **pydantic_mcp_agent.py**: MCP server integration pattern
- **pydantic_web_search_agent.py**: Web search functionality

### Tools (`agent-resources/tools/`)
Reusable tool functions that can be incorporated into agents:
- **web_search.py**: Brave/Google search integration
- **get_github_file.py**: Retrieve files from GitHub repos
- **get_github_file_structure.py**: Get repository structure
- **get_github_repo_info.py**: Fetch repository metadata

### MCP Servers (`agent-resources/mcps/`)
Preconfigured MCP server integrations (12 total):
- **brave_search.json**: Web search via Brave API
- **github.json**: GitHub operations
- **git.json**: Git repository operations
- **file_system.json**: Local file access
- **slack.json**: Slack integration
- **redis.json**: Redis database
- **sqlite.json**: SQLite database
- **qdrant.json**: Qdrant vector DB
- **chroma.json**: Chroma vector DB
- **airtable.json**: Airtable integration
- **google_drive.json**: Google Drive access
- **firecrawl.json**: Web crawling

---

## Installation & Usage

### Prerequisites
- Docker (recommended) OR Python 3.11+
- Supabase account (free tier works)
- API key for OpenAI, Anthropic, or OpenRouter (OR Ollama for local)

### Docker Installation (Recommended)

```bash
# Clone repository
git clone https://github.com/coleam00/archon.git
cd archon

# Build and run (handles both containers automatically)
python run_docker.py

# Access UI at http://localhost:8501
```

### Local Python Installation

```bash
# Clone repository
git clone https://github.com/coleam00/archon.git
cd archon

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run Streamlit UI
streamlit run streamlit_ui.py

# Access UI at http://localhost:8501
```

### Setup Process (via Streamlit UI)

Follow the guided setup in order:

1. **Intro Tab**: Overview and guided setup checklist
2. **Environment Tab**: Configure API keys and model settings
3. **Database Tab**: Set up Supabase vector database
4. **Documentation Tab**: Crawl and index Pydantic AI docs
5. **Agent Service Tab**: Start the FastAPI graph service
6. **Chat Tab**: Interact with Archon to create agents
7. **MCP Tab** (optional): Configure AI IDE integration

### Updating Archon

**Docker:**
```bash
git pull
python run_docker.py  # Rebuilds automatically
```

**Local Python:**
```bash
git pull
pip install -r requirements.txt
streamlit run streamlit_ui.py
```

---

## Common Issues & Solutions

### Issue: MCP container can't resolve host on Linux
**Solution:** Fixed in recent commits (efa348f). Update to latest version.

### Issue: Build fails on lower Python versions
**Solution:** Fixed in commit 661bf42. Ensure Python 3.11+ is installed.

### Issue: Streaming not working with Anthropic/OpenRouter
**Status:** Known limitation. Only OpenAI supports streaming in current UI. Use OpenAI for streaming, or disable streaming for other providers.

### Issue: "No API key provided" error
**Solution:** Configure environment variables in the Environment tab before using other features.

### Issue: Database connection fails
**Solution:** Verify Supabase URL and key in Environment tab. Ensure database table exists (use Database tab to create).

### Troubleshooting Logs
- **General logs**: Check "Agent Service" tab in Streamlit UI
- **MCP-specific logs**: `workbench/logs.txt`

---

## Evolution History

### V1: Single-Agent Foundation
- Basic RAG-powered agent using Pydantic AI
- Supabase vector database
- Simple code generation without validation
- [V1 README](iterations/v1-single-agent/README.md)

### V2: Agentic Workflow (LangGraph)
- Multi-agent system with planning and execution separation
- Reasoning LLM (O3-mini/R1) for architecture planning
- LangGraph for workflow orchestration
- [V2 README](iterations/v2-agentic-workflow/README.md)

### V3: MCP Support
- Integration with AI IDEs (Windsurf, Cursor)
- Automated file creation and dependency management
- FastAPI service for agent generation
- [V3 README](iterations/v3-mcp-support/README.md)

### V4: Streamlit UI Overhaul
- Docker support with two-container architecture
- Comprehensive Streamlit interface
- Guided setup process with interactive tabs
- Environment variable management through UI
- [V4 README](iterations/v4-streamlit-ui-overhaul/README.md)

### V5: Multi-Agent Coding Workflow
- Specialized refiner agents for autonomous improvement
- Prompt, Tools, and Agent refiners working in parallel
- Cohesive initial agent structure before refinement
- Improved LangGraph workflow orchestration
- [V5 README](iterations/v5-parallel-specialized-agents/README.md)

### V6: Tool Library and MCP Integration (CURRENT)
- Comprehensive library of prebuilt tools, examples, and agent templates
- Advisor agent recommends relevant components
- Automatic incorporation of prebuilt components
- Tools refiner validates and optimizes MCP server configurations
- Significantly reduced development time through component reuse
- [V6 README](iterations/v6-tool-library-integration/README.md)

---

## Roadmap

### Planned Iterations

#### V7: LangGraph Documentation
- Enable Archon to build both Pydantic AI AND LangGraph agents
- Crawl and index LangGraph documentation
- Generate multi-agent workflow code
- Support complex state management patterns

#### V8: Self-Feedback Loop
- Automated validation of generated agents
- Runtime error detection and correction
- Self-improvement through error pattern analysis
- Iterative refinement until tests pass

#### V9: Self Agent Execution
- Testing agents in isolated environments
- Integration with [Local AI package](https://github.com/coleam00/local-ai-packaged)
- Performance monitoring and metrics collection
- Empirical iteration based on execution results

#### V10: Multi-Framework Support
- Framework-agnostic agent generation
- Support for LangChain, CrewAI, Agno (Phidata), LlamaIndex
- Framework adapter layer architecture
- Cross-framework pattern translation

#### V11: Autonomous Framework Learning
- Self-updating from new framework documentation
- Error pattern detection and prompt refinement
- Automated example augmentation
- Learning from successful and failed generations

#### V12: Advanced RAG Techniques
- Hierarchical chunking and semantic headers
- Hybrid search (dense + sparse retrievers)
- Query decomposition and expansion
- Re-ranking and cross-framework retrieval
- Version-aware documentation handling

#### V13: MCP Agent Marketplace
- Transform Archon agents into MCP servers
- Package and publish to MCP marketplaces
- Specialized agents for code review, refactoring, testing
- One-click IDE integration

### Planned Integrations
- **LangSmith**: Tracing, debugging, analytics, evaluation
- **Additional Vector DBs**: Pinecone, Qdrant, Milvus, Chroma, Weaviate
- **Local AI Package**: Fully offline operation with local models
- **MCP Marketplace**: Distribution through IDE marketplaces

---

## Contributing

### How to Contribute

We welcome contributions! Priority areas:

1. **Agent-Resources Library**
   - Add example agents demonstrating new patterns
   - Create reusable tools for common tasks
   - Add MCP server configurations for new services

2. **Documentation**
   - Improve tutorials and guides
   - Add use case examples
   - Document best practices

3. **Bug Fixes**
   - Check [GitHub Issues](https://github.com/coleam00/archon/issues)
   - See [Kanban Board](https://github.com/users/coleam00/projects/1)

4. **Framework Support**
   - Help implement V7-V13 features
   - Add support for new LLM providers
   - Integrate additional vector databases

### Contribution Guidelines

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes and test thoroughly
4. Commit with clear messages: `git commit -m "Add feature: description"`
5. Push to your fork: `git push origin feature/your-feature`
6. Submit a Pull Request

### Community Resources
- **Community Forum**: [oTTomator Think Tank - Archon](https://thinktank.ottomator.ai/c/archon/30)
- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and ideas
- **Kanban Board**: [Feature tracking](https://github.com/users/coleam00/projects/1)

---

## Code Guidelines

### File Organization Conventions

- **Agent prompts**: Keep in `agent_prompts.py` with clear docstrings
- **Tools**: Separate file `agent_tools.py` with type hints
- **Dependencies**: Use dataclasses for dependency injection
- **State**: Use TypedDict for LangGraph state schemas
- **Logging**: Use Logfire for observability (configure with `send_to_logfire='never'` for privacy)

### Coding Standards

```python
# Always use type hints
async def my_function(param: str, ctx: RunContext[MyDeps]) -> Dict[str, Any]:
    """Clear docstring explaining purpose.

    Args:
        param: Description of parameter
        ctx: RunContext with dependencies

    Returns:
        Description of return value
    """
    pass

# Use dataclasses for dependencies
from dataclasses import dataclass

@dataclass
class MyDeps:
    client: AsyncClient
    api_key: str | None

# Use TypedDict for state
from typing import TypedDict

class MyState(TypedDict):
    user_input: str
    result: str
```

### Agent Creation Patterns

When creating agents with Pydantic AI:

```python
from pydantic_ai import Agent, RunContext

# Define dependencies
@dataclass
class AgentDeps:
    # Add required dependencies here
    pass

# Create agent with proper configuration
my_agent = Agent(
    'openai:gpt-4o-mini',
    system_prompt="Clear, concise system prompt",
    deps_type=AgentDeps,
)

# Define tools with proper type hints and docstrings
@my_agent.tool
async def my_tool(ctx: RunContext[AgentDeps], param: str) -> str:
    """Tool description for the LLM.

    Args:
        param: Parameter description

    Returns:
        Return value description
    """
    # Implementation
    return result
```

---

## Testing

### Current Testing Status
- Manual testing through Streamlit UI
- Integration testing during development
- Community testing through GitHub issues

### Future Testing Plans (V8)
- Automated unit tests for agents
- Integration tests for workflow
- Performance benchmarks
- Regression testing suite

---

## Performance Considerations

### Token Usage
- RAG retrieval is optimized to fetch only relevant chunks
- Documentation pages are chunked for efficient retrieval
- Reasoning models (o3-mini) are used only for scope definition

### Latency
- Parallel refiner agents reduce overall refinement time
- Docker containers provide consistent performance
- Local Ollama support for faster iteration (no API calls)

### Cost Optimization
- Use cheaper models (gpt-4o-mini) for primary coding
- Reserve expensive models (o3-mini, Claude Opus) for reasoning
- Local models via Ollama eliminate API costs entirely

---

## Security & Privacy

### API Key Management
- All keys stored in `workbench/env_vars.json` (gitignored)
- Never commit API keys to version control
- Use environment profiles for different contexts

### Data Privacy
- Logfire configured with `send_to_logfire='never'` by default
- All data stays local unless explicitly configured
- Supabase database under your control

### MCP Security
- MCP server runs in isolated container
- Communication via HTTP on localhost only
- Logs to local file for transparency

---

## Additional Resources

### Official Documentation
- [Pydantic AI Docs](https://ai.pydantic.dev/)
- [LangGraph Docs](https://langchain-ai.github.io/langgraph/)
- [Supabase Docs](https://supabase.com/docs)
- [MCP Protocol](https://modelcontextprotocol.io/)

### Archon-Specific Resources
- [Main README](README.md)
- [Community Forum](https://thinktank.ottomator.ai/c/archon/30)
- [GitHub Kanban](https://github.com/users/coleam00/projects/1)
- [Version-Specific READMEs](iterations/)

### Learning Resources
- Each iteration directory contains detailed documentation
- `streamlit_pages/future_enhancements.py` - Comprehensive roadmap
- Example agents in `agent-resources/examples/`

---

## FAQ

### Q: Can Archon build agents for frameworks other than Pydantic AI?
**A:** Currently no (V6), but LangGraph support is planned for V7, and multi-framework support for V10.

### Q: Can I use Archon completely offline?
**A:** Partially. You can use Ollama for local LLMs, but Supabase requires internet. V9 will integrate Local AI package for fully offline operation.

### Q: How do I add my own tools to the library?
**A:** Add Python files to `agent-resources/tools/` following the existing patterns. Submit a PR to share with the community!

### Q: Can I use Archon commercially?
**A:** Yes! Archon is MIT licensed. Use it freely in commercial projects.

### Q: How does Archon compare to Bolt.new or v0.dev?
**A:** Archon focuses specifically on AI agent creation, not web applications. It uses multi-agent workflows and RAG for specialized agent generation.

### Q: Can Archon improve itself?
**A:** Not yet, but this is planned! V8 adds self-feedback loops, and V11 adds autonomous framework learning.

### Q: What if my generated agent doesn't work?
**A:** Use the refinement process! Ask Archon to "refine" the agent, or provide specific feedback about what's not working. V8 will add automated testing.

---

## License

MIT License - See [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- Built with [Pydantic AI](https://ai.pydantic.dev/) by Samuel Colvin
- Orchestrated with [LangGraph](https://langchain-ai.github.io/langgraph/)
- Powered by [Supabase](https://supabase.com/)
- Created by [Cole Medin](https://github.com/coleam00)
- Community contributions via [oTTomator Think Tank](https://thinktank.ottomator.ai/c/archon/30)

---

**For version-specific details, see the READMEs in the `iterations/` directory.**

**Questions? Join the [Archon community forum](https://thinktank.ottomator.ai/c/archon/30)!**
