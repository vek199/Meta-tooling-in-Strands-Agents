# Dynamic API Meta-Tooling Agent

An AI agent that creates its own REST API tools at runtime using LLM-powered code generation.

## Quick Start

```bash
source venv/bin/activate
python api_meta_agent.py
```

## Demo

```
> Create a tool to search GitHub repositories
> Search for "strands agents" repos
> list tools
> exit
```

## How It Works

1. You describe an API tool in natural language
2. The LLM generates Python code using the `editor` tool
3. The tool is loaded dynamically via `load_tool`
4. Use the new tool immediately - no restart needed

## Stack

- **AWS Bedrock** - Claude model provider
- **Strands Agents** - Agent framework
- **strands_tools** - editor, shell, load_tool

## Files

```
api_meta_agent.py    # Main agent
generated_tools/     # Auto-created API tools
```
