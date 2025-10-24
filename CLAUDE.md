# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Kimi CLI is an interactive command-line AI coding agent built with Python 3.13+. It provides a shell-like interface for software development tasks with support for Agent Client Protocol (ACP), MCP (Model Context Protocol) integration, and Zsh integration.

## Development Commands

**Setup and dependencies:**
```bash
make prepare              # Sync dependencies using locked versions (includes downloading deps)
# or: uv sync --frozen
```

**Code quality:**
```bash
make format              # Auto-format with ruff
make check               # Run linting and type checking
# Individual commands:
# uv run ruff check --fix && uv run ruff format
# uv run pyright
```

**Testing:**
```bash
make test                # Run all tests with pytest
# or: uv run pytest tests -vv

# Run specific test file:
uv run pytest tests/test_bash.py -vv

# Run specific test:
uv run pytest tests/test_bash.py::test_bash_tool -vv
```

**Building:**
```bash
make build               # Build standalone executable with PyInstaller
# or: uv run pyinstaller kimi.spec
```

## Architecture Overview

### Core Components

**Soul Architecture** (`src/kimi_cli/soul/`)
The "soul" is the agent execution engine:
- `KimiSoul`: Main agent execution loop with retry mechanisms
- `Context`: Session history and message management
- `DenwaRenji`: Communication hub that coordinates tool execution and dependency injection
- `Toolset`: Manages tool loading and provides runtime tool access
- Event-driven architecture with configurable retry logic

**Agent System** (`src/kimi_cli/agent.py`)
- YAML-based agent specifications in `src/kimi_cli/agents/`
- System prompts as markdown templates with variable substitution
- Builtin system prompt variables:
  - `${KIMI_NOW}`: Current timestamp
  - `${KIMI_WORK_DIR}`: Working directory path
  - `${KIMI_WORK_DIR_LS}`: Directory listing output
  - `${KIMI_AGENTS_MD}`: Content of AGENTS.md
- Agent extension mechanism: agents can extend other agents
- Tool exclusion: agents can exclude specific tools from parent agents

**Tool System** (`src/kimi_cli/tools/`)
Modular tool architecture organized by category:
- `bash/`: Shell command execution with streaming output
- `file/`: ReadFile, WriteFile, Glob, Grep, StrReplaceFile, PatchFile
- `web/`: SearchWeb, FetchURL
- `task/`: Subagent delegation system
- `todo/`: SetTodoList for task management
- `think/`: Internal reasoning tool
- `dmail/`: Time-travel messaging between tool invocations
- `mcp/`: MCP integration for external tools

Each tool is a Python class with dependency injection support via `DenwaRenji`.

**UI Modes** (`src/kimi_cli/ui/`)
Three distinct user interfaces:
- `shell/`: Interactive terminal mode (default) with prompt-toolkit
- `print/`: Non-interactive mode for scripting and batch processing
- `acp/`: Agent Client Protocol server for editor integration (e.g., Zed)

### Key Design Patterns

**Dependency Injection via DenwaRenji:**
Tools receive dependencies (config, LLM, session, approval) through the DenwaRenji hub rather than direct instantiation.

**Agent Composition:**
- Agents defined declaratively in YAML
- System prompts as separate markdown files
- Tool lists reference Python classes by import path (e.g., `kimi_cli.tools.bash:Bash`)
- Subagents registered in agent spec for task delegation

**Async-First:**
All core components use asyncio. The soul execution loop, tool calls, and UI interactions are async.

**Session Management:**
- Sessions stored in `~/.kimi/metadata.json`
- Conversation history persisted to `~/.kimi/sessions/<session_id>/`
- Support for continuing previous sessions

## Important Conventions

**Type Checking:**
- Standard mode for most code
- Strict mode enforced for `src/kimi_cli/soul/` and `src/kimi_cli/utils/`
- Configuration in `pyrightconfig.json`

**Code Style:**
- Line length: 100 characters
- Ruff for formatting with rules: E, F, UP, B, SIM, I
- Type hints required and enforced by pyright

**Testing:**
- Tests use pytest with async support (`pytest-asyncio`)
- Mock LLM providers for deterministic testing
- Comprehensive fixtures in `tests/conftest.py`
- Test file naming: `test_*.py`

**Configuration:**
- User config: `~/.kimi/config.json`
- Default config includes LLM provider settings, model configs, loop control parameters

**Tool Development:**
1. Create tool class in appropriate subdirectory under `src/kimi_cli/tools/`
2. Use kosong's `SimpleTool` or `ToolType` for schema definition
3. Accept dependencies via constructor (injected by DenwaRenji)
4. Register in agent YAML by import path

**Agent Development:**
1. Create directory under `src/kimi_cli/agents/`
2. Add `agent.yaml` with agent specification
3. Add `system.md` with prompt template
4. Optionally add `sub.yaml` for subagent definitions
5. Reference builtin tools or custom tools by import path

## Special Files

- `AGENTS.md`: Project-specific architecture documentation (automatically injected into system prompts)
- `src/kimi_cli/deps/`: Contains dependencies for building standalone executable
- `kimi.spec`: PyInstaller specification for building standalone binary
