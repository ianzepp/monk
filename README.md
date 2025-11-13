# Monk Platform

**Multi-Tenant Platform-as-a-Service with Universal Access**

Monk is a complete, lightweight PaaS ecosystem that enables rapid development of multi-tenant SaaS applications through schema-first design. Access your data through CLI, Web UI, FTP, IRC, or AI agents - all backed by the same PostgreSQL multi-tenant core.

## Executive Summary

The Monk platform provides a modern, schema-first approach to building multi-tenant applications. Define your data models using JSON schemas, and Monk automatically generates RESTful APIs, handles tenant isolation, manages authentication, and provides multiple access interfaces. Whether you're building a traditional web application, integrating with legacy systems, or creating AI-powered workflows, Monk adapts to your needs.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Access Layers                            │
├──────────────┬──────────────┬──────────────┬────────────────────┤
│  monk-cli    │  monk-uix    │  monk-ftp    │    monk-irc       │
│  (CLI)       │  (Web UI)    │  (FTP)       │    (IRC)          │
│              │              │              │                    │
│  monk-mcp    │              │              │                    │
│  (AI Agent)  │              │              │                    │
└──────────────┴──────────────┴──────────────┴────────────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │     monk-api        │
                    │  (Core Backend)     │
                    │  Hono + TypeScript  │
                    └─────────────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │    PostgreSQL       │
                    │  Multi-Tenant DBs   │
                    └─────────────────────┘
```

**Core Design Principles:**
- Schema-first development with JSON Schema validation
- Multi-tenant architecture with automatic database isolation
- Ring-based observer system for extensible business logic
- Protocol-agnostic access through multiple interfaces
- Ultra-lightweight framework stack (Hono ~50KB vs Express ~200KB)

## Use Cases & Examples

### 1. Rapid SaaS Application Development
Build a multi-tenant project management application in hours instead of weeks:
- Define schemas for projects, tasks, users, comments
- Monk generates REST APIs automatically with validation
- Use monk-uix for web interface or build custom frontend
- Tenant isolation and authentication handled automatically

### 2. Legacy System Modernization
Migrate FTP-based workflows to modern APIs without disrupting existing processes:
- Keep using existing FTP clients (FileZilla, WinSCP)
- monk-ftp translates FTP commands to HTTP API calls
- Gradual migration: start with API access, maintain FTP compatibility
- Data stored in PostgreSQL with full query capabilities

### 3. Real-Time Chat with Persistent Storage
Deploy an IRC server with full message history and multi-server capability:
- Standard IRC protocol for client compatibility
- All messages, users, channels stored in PostgreSQL
- Query message history, analyze channel activity
- Scale across multiple servers with shared database

### 4. AI-Powered Data Management
Let AI agents create and manage complex multi-tenant applications:
- "Create a research database for tracking ECDO geological theories"
- monk-mcp translates high-level intent to 20+ CLI operations
- Automatic schema design, data import, tenant configuration
- AI can query, update, and analyze data through natural language

### 5. Personal Data Organization
Transform unstructured markdown files into queryable databases:
- Import markdown tables, CSV files, JSON exports
- Automatic schema generation from data patterns
- Query with SQL-like filters: "Show all items purchased last month"
- Access via CLI, web, or AI agents

## Component Projects

### monk-api - Core Backend Platform

**GitHub:** [https://github.com/ianzepp/monk-api](https://github.com/ianzepp/monk-api)

The foundational backend that powers the entire Monk ecosystem. Built with Hono and TypeScript, monk-api provides an ultra-lightweight, high-performance PaaS backend with schema-first development and sophisticated multi-tenant architecture.

**Key Features:**
- **Schema-First Development**: Define data models using JSON Schema with automatic REST endpoint generation
- **Multi-Tenant Architecture**: Dedicated PostgreSQL database per tenant with JWT-based routing
- **Ring-Based Observer System**: Sophisticated event-driven business logic with 10 execution rings (0-9)
- **Ultra-Fast Performance**: Hono framework (~50KB) with 15x faster schema access through SHA256 caching
- **Multi-Runtime Support**: Runs on Node.js, Bun, Deno, or Cloudflare Workers

**Technical Architecture:**
- RESTful API with consistent array/object patterns
- AJV JSON Schema validation for all data operations
- Raw SQL execution without ORM overhead
- Comprehensive audit trails and security features
- Horizontal scaling through tenant distribution

**Observer System:**
Execution rings provide predictable business logic flow:
- Ring 0-2: Input validation and transformation
- Ring 3-5: Business logic and authorization
- Ring 6: Database execution
- Ring 7-8: Audit logging and integrations
- Ring 9: Response transformation

**API Design Patterns:**
```bash
GET  /api/data/users      # List all users (array response)
POST /api/data/users      # Create users - bulk operations (array input)
GET  /api/data/users/123  # Get specific user (object response)
PUT  /api/data/users/123  # Update specific user (object input)
```

**Performance Optimizations:**
- Schema caching with SHA256 fingerprinting (15x improvement)
- Connection pooling for database efficiency
- Minimal memory footprint (~50KB framework vs ~200KB traditional)

**Use Cases:**
- SaaS application backends with automatic multi-tenancy
- API-first development with schema-driven endpoints
- Microservices with observer-based extensibility
- High-performance APIs with minimal resource overhead

**Documentation:**
- Complete setup: [INSTALL.md](https://github.com/ianzepp/monk-api/blob/main/INSTALL.md)
- Developer guide: [docs/DEVELOPER.md](https://github.com/ianzepp/monk-api/blob/main/docs/DEVELOPER.md)
- Observer system: [docs/OBSERVERS.md](https://github.com/ianzepp/monk-api/blob/main/docs/OBSERVERS.md)
- API reference: [docs/API.md](https://github.com/ianzepp/monk-api/blob/main/docs/API.md)

---

### monk-cli - Command-Line Interface

**GitHub:** [https://github.com/ianzepp/monk-cli](https://github.com/ianzepp/monk-cli)

Comprehensive command-line interface providing complete remote API management, tenant administration, and development workflow automation. Built with Bashly framework with 50+ individual commands.

**Key Features:**
- **Universal Output Formats**: Global `--text` and `--json` flags for human and machine-readable output
- **Multi-Tenant Filesystem Interface**: Unix-like commands (ls, cat, rm, stat) for exploring API data
- **Cross-Tenant Operations**: Path-based and flag-based tenant routing for multi-environment workflows
- **Complete API Coverage**: Full command-line access to all monk-api functionality
- **Smart Data Operations**: Intelligent array/object handling with compact JSON output
- **Bulk Operations**: Batch processing with immediate execution and enterprise Filter DSL
- **Multi-Server Management**: Clean server registry with health monitoring and context switching
- **Advanced Authentication**: JWT session management with external token import

**Command Categories:**

**Infrastructure & Setup:**
```bash
monk init                           # Initialize CLI configuration
monk server add local localhost:9001 # Register server endpoint
monk tenant add my-app "My App"     # Register tenant
```

**Authentication:**
```bash
monk auth login my-app admin        # JWT authentication
monk auth token                     # Display current token
monk auth status                    # Check authentication status
```

**Data Operations:**
```bash
monk data select users              # List all users (compact JSON)
monk data create users < data.json  # Bulk create from file
monk data update users/123 < user.json # Update specific record
monk data delete users/123          # Delete record
```

**Schema Management:**
```bash
monk describe select users          # View schema definition
monk describe create users < schema.json # Create new schema
monk describe update users < schema.json # Modify schema
```

**Filesystem Interface:**
```bash
monk fs ls /data/                   # Browse current project
monk fs cat /data/users/user-123.json # Read complete record
monk fs cat /data/users/user-123/email # Read specific field
monk fs rm /data/users/user-123     # Delete record
```

**Advanced Features:**
```bash
monk find users --filter '{"role":"admin"}' # Enterprise filtering
monk bulk create < batch.json       # Bulk operations
monk project init "My App" --create-user admin --auto-login # Quick setup
```

**Output Formats:**
- Text mode: Human-readable tables and formatted output
- JSON mode: Compact single-line for automation and parsing
- Schema definitions: Native JSON format

**Use Cases:**
- Remote API administration and tenant management
- CLI-driven development and testing workflows
- Automation scripts for CI/CD pipelines
- Multi-environment management (dev, staging, production)
- Rapid prototyping with single-command project setup

**Documentation:**
- Installation: [INSTALL.md](https://github.com/ianzepp/monk-cli/blob/main/INSTALL.md)
- Command reference: [docs/](https://github.com/ianzepp/monk-cli/tree/main/docs)
- Practical examples: [examples/](https://github.com/ianzepp/monk-cli/tree/main/examples)

---

### monk-uix - Web User Interface

**GitHub:** [https://github.com/ianzepp/monk-uix](https://github.com/ianzepp/monk-uix)

React-based web application providing a modern, responsive interface for interacting with monk-api. Built with Vite, React Router, and TanStack React Table for high-performance data management.

**Key Features:**
- **Schema Exploration**: Browse and search across all tenant schemas
- **Data Management**: Create, read, update, delete records with form validation
- **Multi-Tenant Support**: Seamless tenant switching and context management
- **Real-Time Updates**: Live data synchronization with monk-api
- **Table Views**: Powerful data tables with sorting, filtering, and pagination
- **Responsive Design**: Mobile-friendly interface for on-the-go access

**Technical Stack:**
- React 19 with modern hooks and patterns
- Vite for ultra-fast development and builds
- React Router for client-side navigation
- TanStack React Table for advanced data grids
- TypeScript for type-safe development

**Use Cases:**
- Web-based administration interface for monk-api
- End-user applications for multi-tenant SaaS
- Data exploration and analytics dashboards
- Mobile-friendly data access
- Rapid prototyping of custom interfaces

**Status:** Active development - basic functionality implemented, advanced features in progress

**Documentation:**
- Setup instructions in project repository
- Integration guide with monk-api

---

### monk-ftp - FTP Protocol Bridge

**GitHub:** [https://github.com/ianzepp/monk-ftp](https://github.com/ianzepp/monk-ftp)

Standalone FTP server that acts as a protocol translation layer between traditional FTP clients and monk-api. Enables legacy FTP workflows to work seamlessly with modern HTTP APIs and PostgreSQL storage.

**Key Features:**
- **Complete FTP Protocol**: Full RFC-compliant FTP server implementation
- **Monk API Integration**: Direct translation of FTP operations to HTTP API calls
- **Legacy Compatibility**: Works with any standard FTP client (FileZilla, WinSCP, etc.)
- **Authentication Bridge**: FTP user/pass mapped to JWT tokens
- **File System Abstraction**: Virtual file system backed by monk-api data structures

**FTP Commands Implemented (16 total):**
- Connection: `USER`, `PASS`, `CLNT`
- Navigation: `PWD`, `CWD`, `CDUP`, `LIST`
- Transfer: `RETR` (download), `STOR` (upload), `APPE` (append)
- Information: `SIZE`, `MDTM`, `STAT`
- Management: `DELE` (delete)
- Modes: `PASV` (passive mode)
- Help: `HELP`

**Protocol Translation:**
```
FTP Client                  monk-ftp                monk-api
─────────                   ────────                ────────
USER admin        ──>   Auth request       ──>   JWT token
PASS secret
LIST /data        ──>   GET /api/data      ──>   [records]
RETR file.txt     ──>   GET /api/data/123  ──>   {record}
STOR upload.txt   ──>   POST /api/data     ──>   {success}
```

**Integration Benefits:**
- Zero disruption to existing FTP-based workflows
- Gradual migration path from FTP to modern APIs
- Enterprise compatibility with legacy processes
- Full data persistence in PostgreSQL
- Modern query capabilities on FTP-uploaded data

**Use Cases:**
- Migrating legacy FTP systems to modern architecture
- Supporting existing FTP workflows during API adoption
- Providing familiar interface for non-technical users
- Enterprise integration with legacy FTP processes
- Development and testing of API-backed file operations

**Documentation:**
- Setup and configuration: [DEVELOPER.md](https://github.com/ianzepp/monk-ftp/blob/main/DEVELOPER.md)
- Protocol implementation details in source code

---

### monk-irc - IRC Protocol Server

**GitHub:** [https://github.com/ianzepp/monk-irc](https://github.com/ianzepp/monk-irc)

IRC protocol server with full message persistence backed by monk-api. Provides real-time chat with IRC protocol compatibility while storing all users, channels, messages, and memberships in PostgreSQL.

**Key Features:**
- **Hybrid State Model**: In-memory for real-time performance, PostgreSQL for persistence
- **Full IRC Protocol**: RFC 1459/2812 compliance with 13 core commands
- **Persistent Storage**: All messages, users, channels stored in database
- **Standard Clients**: Works with any IRC client (irssi, WeeChat, HexChat)
- **Message History**: Full conversation history queryable via monk-api
- **Multi-Tenant**: Each IRC server instance operates on dedicated tenant

**IRC Commands Implemented:**
- Registration: `NICK`, `USER`
- Channels: `JOIN`, `PART`, `NAMES`, `LIST`, `TOPIC`
- Messaging: `PRIVMSG`
- Information: `WHO`, `WHOIS`
- Management: `MODE`
- Connection: `PING`, `QUIT`

**Data Model:**
Four main schemas store all IRC state:
- `irc_users`: User profiles with nicknames, hostnames, registration timestamps
- `irc_channels`: Channel definitions with topics and modes
- `irc_channel_members`: Junction table for channel membership
- `irc_messages`: Complete message history with timestamps and routing

**Hybrid Architecture:**
```
In-Memory (Fast)              Persistent (monk-api)
────────────────              ─────────────────────
Active connections            User profiles
Nickname mapping              Channel definitions
Channel membership            Message history
Real-time routing             Audit trails
```

**Message Flow Example:**
```
1. Client: PRIVMSG #general :Hello world
2. Server: Parse IRC protocol message
3. In-memory: Find all connections in #general
4. Broadcast: Send to connected users (real-time)
5. Async persist: POST /api/data/irc_messages
6. On reconnect: Retrieve history from database
```

**Use Cases:**
- Internal team chat with full message persistence
- Community forums with IRC interface
- Message archival and analytics
- IRC bouncers with shared history
- Multi-server chat networks with shared database

**Known Limitations:**
- Single server (no server-to-server protocol)
- Service account authentication (one JWT for all users)
- In-memory filtering (fetches all records)
- No message history replay on JOIN

**Future Enhancements:**
- API-side filtering and pagination
- Per-user JWT tokens for ACL integration
- Channel operator privileges (KICK, BAN)
- Message history replay on channel join
- SSL/TLS support

**Documentation:**
- Complete README with architecture details in repository
- Schema definitions in `schemas/` directory
- Integration guide with monk-cli

---

### monk-mcp - Model Context Protocol Server

**GitHub:** [https://github.com/ianzepp/monk-mcp](https://github.com/ianzepp/monk-mcp)

Model Context Protocol server that acts as a specialized AI agent for monk-api operations. Enables external AIs to perform complex multi-step workflows through simple high-level tool calls, dramatically reducing context consumption and complexity.

**Status:** Planning phase - comprehensive design document completed

**Core Concept:**
Transform 20+ sequential CLI operations into single high-level MCP tool calls. Instead of an external AI learning all monk-cli commands and orchestrating complex workflows, monk-mcp acts as a specialized agent that understands Monk deeply and exposes simple, powerful operations.

**The Problem It Solves:**
```
Without monk-mcp (20+ interactions):
─────────────────────────────────────
User: "Create a research database for ECDO theories"
AI must:
  1. monk server use local
  2. monk auth register ecdo-research admin
  3. Design 5 schemas manually...
  4. monk describe create research_topics < schema1.json
  5. monk describe create ideas < schema2.json
  ... (15 more commands)
  20. Import files, configure permissions, etc.

With monk-mcp (1 interaction):
──────────────────────────────
User: "Create a research database for ECDO theories"
AI calls: create_project({
  tenant: "ecdo-research",
  project_type: "research",
  import_from: "/path/to/notes/"
})
monk-mcp handles everything internally
```

**Planned MCP Tools (Phase 1):**

**Tool: `create_project`**
Universal project creation with intelligent schema design:
```typescript
{
  tenant: "my-project",
  project_type: "research" | "inventory" | "blog" | "wiki" | "archive",
  inventory_type?: "firearms" | "vehicles" | "collectibles",
  archive_type?: "ai_conversations" | "documents",
  import_from?: "/path/to/data"
}
```

Supported project templates:
- `research`: topics, ideas, documents, references, correlations
- `inventory`: items, categories, locations, maintenance, transactions
- `inventory:firearms`: firearms, optics, NFA items, ammunition, configurations
- `blog`: posts, tags, categories, authors, comments
- `wiki`: pages, categories, revisions, links, media
- `archive`: generic time-based archival storage
- `archive:ai_conversations`: conversations, messages, topics, projects

**Tool: `query_monk_data`**
Natural language queries across schemas:
```typescript
{
  tenant: "my-project",
  query: "Show all high-confidence ideas from last month",
  schema?: "ideas"
}
```

**Tool: `bulk_import_content`**
Import files/folders into schemas:
```typescript
{
  tenant: "my-project",
  source_path: "/path/to/files",
  content_type: "markdown" | "json" | "csv",
  target_schema: "documents"
}
```

**Planned Features (Phase 2):**
- AI-powered schema analysis and design
- Cross-tenant search and correlation
- Schema evolution suggestions
- Automated data migration tools

**Use Case Examples:**

**1. Research Project Tracking:**
"Create a database for ECDO geological research with document import"
- monk-mcp creates tenant, designs 5 schemas, imports files
- Returns summary: 48 documents imported, 12 topics extracted

**2. Firearms Inventory:**
"Import my firearms.md markdown table into a proper database"
- monk-mcp recognizes specialized inventory type
- Creates 8 schemas (firearms, optics, NFA, ammunition, etc.)
- Parses markdown table, imports 37 firearms + accessories

**3. AI Conversation Archive:**
"Archive all my OpenCode conversations for future querying"
- monk-mcp creates conversation archive schemas
- Imports 48 conversations, 327 messages
- Enables queries: "What did I discuss about Monk API last month?"

**Integration:**
Works with any MCP-compatible AI client:
- Claude Desktop
- IDEs with MCP support
- Custom automation tools
- AI-powered dashboards

**Technical Approach:**
- TypeScript with MCP SDK
- Wraps monk-cli for operations (Phase 1)
- Direct HTTP API integration (Phase 2 optimization)
- Template library for common schemas
- AI-powered schema generation (Phase 2)

**Documentation:**
- Comprehensive planning document: [PLAN.md](https://github.com/ianzepp/monk-mcp/blob/main/PLAN.md)
- 30+ pages of detailed design, use cases, and implementation strategy

---

## Project Status

| Project | Status | Language | Version |
|---------|--------|----------|---------|
| monk-api | Production | TypeScript | 1.x |
| monk-cli | Production | Bash/Bashly | 2.2+ |
| monk-uix | Active Development | React/TypeScript | 0.x |
| monk-ftp | Beta | TypeScript | 0.x |
| monk-irc | Beta | TypeScript | 0.x |
| monk-mcp | Planning | TypeScript | 0.x |

## Technology Stack Summary

**Backend:**
- Hono (ultra-fast web framework, ~50KB)
- TypeScript (type-safe development)
- PostgreSQL (multi-tenant databases)
- AJV (JSON Schema validation)

**CLI & Tools:**
- Bashly (CLI framework)
- Shell scripting (modular commands)
- jq (JSON processing)

**Frontend:**
- React 19 (modern UI framework)
- Vite (fast build tooling)
- React Router (client-side routing)
- TanStack React Table (data grids)

**Protocol Servers:**
- Node.js (TypeScript runtime)
- Custom protocol implementations (FTP, IRC)
- MCP SDK (AI agent integration)

## Getting Started

Each component project has its own setup documentation:

1. **Start with monk-api**: Set up the core backend
   - [Installation Guide](https://github.com/ianzepp/monk-api/blob/main/INSTALL.md)
   - Requires Node.js and PostgreSQL

2. **Add monk-cli**: Install command-line interface
   - [Installation Guide](https://github.com/ianzepp/monk-cli/blob/main/INSTALL.md)
   - Single binary installation, no dependencies

3. **Choose your interface:**
   - **monk-uix**: Web interface for browser-based access
   - **monk-ftp**: FTP access for legacy workflows
   - **monk-irc**: Chat interface for team communication
   - **monk-mcp**: AI agent integration (coming soon)

## Development Roadmap

**Completed:**
- Core backend with multi-tenant architecture
- Complete CLI with 50+ commands
- FTP and IRC protocol bridges
- Basic web UI functionality

**In Progress:**
- monk-uix advanced features (schema editor, bulk operations)
- monk-mcp implementation (AI agent tools)
- Enhanced documentation and examples

**Planned:**
- Additional protocol bridges (WebDAV, SMTP)
- Advanced analytics and reporting
- Cloud deployment templates
- Plugin system for custom observers
- GraphQL API layer
- Real-time WebSocket subscriptions

## Contributing

Each project has its own contribution guidelines. General principles:

- Schema-first design for all data models
- Comprehensive testing (shell scripts + TypeScript)
- Clean separation of concerns
- Minimal dependencies
- Extensive documentation

## License

All Monk projects are MIT licensed. See individual project repositories for details.

## Author

Ian Zepp <ian.zepp@protonmail.com>

---

**Last Updated:** November 2025
