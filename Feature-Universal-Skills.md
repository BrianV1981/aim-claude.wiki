# Key Feature: The Universal Skills Framework (MCP-Driven Actions)

**The Problem:** Every AI coding agent handles "tools" or "skills" differently. Each CLI uses its own plugin or hook system. If you write a brilliant Python script to query your company's Jira board, you have to rewrite the wrapper logic for each CLI you want to support.

**The Solution:** The A.I.M. Universal Skills Framework. A "Write Once, Run Anywhere" tool execution layer powered entirely by the **Model Context Protocol (MCP)**.

---

## 1. The Logic (Why MCP?)
Instead of building a proprietary "A.I.M. Plugin System" that only works with our exoskeleton, A.I.M. turns the entire problem sideways. 

A.I.M. already runs a persistent background `fastmcp` server (`scripts/mcp_server_claude.py`) to expose the [[Layered Engram Architecture|Layered-Engram-Architecture]] (Engram DB) to external applications. 

The Universal Skills Framework simply extends that existing server. Rather than teaching the *agent* how to run a tool, A.I.M. teaches the *MCP Server* how to run the tool. Because Cursor, VS Code, Claude Code, and Gemini all speak MCP natively, they automatically inherit every skill you write.

## 2. How it Works (The Execution)

### Step 1: Drop the Script
You create a simple executable script (Python, Bash, Node) that does a specific job (e.g., `deploy_to_aws.py` or `fetch_jira_ticket.sh`). 
You drop it into the `skills/` directory.

### Step 2: Write the Manifest
You place a tiny `SKILL.md` or `skill.json` file next to it. This file tells the MCP server:
- **The Name:** `fetch_jira`
- **The Description:** "Fetches a Jira ticket by ID."
- **The Arguments:** `ticket_id (string)`

### Step 3: The Translation Layer
When A.I.M.'s MCP server starts up, it recursively scans the `skills/` directory. For every valid script it finds, it dynamically registers a new tool endpoint on the MCP server.

### Step 4: The Execution
When Claude Code connects to the A.I.M. MCP server, it instantly sees the `fetch_jira` tool. 
1. Claude decides to call the tool.
2. It sends the JSON payload to the MCP Server.
3. The MCP Server executes your `fetch_jira.sh` script on the local machine.
4. The MCP Server returns the `stdout` back to Claude.

> ⚠️ **SECURITY SANDBOX:** All skills execute inside a `bubblewrap` (`bwrap`) sandbox. They run with a read-only system mount, no network access, archive-only write access, and a 60-second hard timeout for absolute safety against rogue code execution.

## 3. The Ultimate Value Proposition
**Total CLI Agnosticism.**
If you switch to a different AI CLI tomorrow, you do not lose a single custom tool. You don't have to rewrite any wrappers. 

Because A.I.M. acts as the central nervous system (The MCP Host), any agent you plug into it instantly inherits your entire arsenal of custom actions. You build your toolkit for the *environment*, not for the *agent*.