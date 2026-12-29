# KeyMesh Audit (`keymesh-audit`)

Zero-network blast-radius scanner and child-process memory isolation CLI for autonomous AI agents and Model Context Protocol (MCP) servers.

## Why KeyMesh?
Enterprises are deploying autonomous AI agents faster than human employees—handing them long-lived static credentials (`AKIA...`, OpenAI, Stripe, GitHub, and database URIs) inside `.env` and `mcp.json` files. If a single agent is compromised via prompt injection, attackers steal those permanent keys and compromise the entire cloud environment.

**KeyMesh** is the **Zero-Trust Identity & Policy Control Plane for Autonomous AI Agents**:
- **Zero-Network Discovery (`keymesh-audit .`):** Scans agent workspaces locally (`0` bytes sent over the network) to surface standing credentials and blast-radius risks.
- **Subprocess RAM Isolation (`keymesh-audit run -- <cmd>`):** Strips static master keys from child process memory before execution and injects ephemeral session tokens.
- **Inline Tool-Call Policies & Multi-API Proxy:** Enforces Cedar/OPA guardrails on every tool call and proxies AWS, Stripe, OpenAI, and database credentials without exposing real secrets to the agent.

## Quickstart (Zero Network Calls)

Install directly from GitHub:
```bash
pip install git+https://github.com/salehauwal/keymesh-audit.git
keymesh-audit .
```

Wrap an agent or command to strip static keys from child process RAM:
```bash
keymesh-audit run -- python your_agent.py
```

Or inspect and run the single-file script directly:
```bash
git clone https://github.com/salehauwal/keymesh-audit.git
cd keymesh-audit
python keymesh_audit.py .
```

## Live Control Plane & Demo
- **Interactive Control Plane:** https://usekeymesh.tech
- **90s Exploit-to-Remediation Demo:** (https://youtu.be/3GazL0uDhqM)
