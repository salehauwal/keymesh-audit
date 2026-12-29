# KeyMesh Audit (`keymesh-audit`)

Zero-network, 100% offline blast-radius scanner for autonomous AI agents and Model Context Protocol (MCP) server configurations.

## Why KeyMesh?
Autonomous AI agents and MCP servers frequently inherit long-lived static credentials (`AKIA...`, OpenAI, Stripe, GitHub, and database URIs) from `.env` and `mcp.json` files. If an agent is compromised via prompt injection, attackers gain unrestricted lateral movement.

`keymesh-audit` scans your local workspace offline (0 bytes sent over the network) to surface standing credentials and generate scoped, ephemeral AWS STS remediation commands.

## Quickstart (Zero Network Calls)

Install directly from GitHub:
```bash
pip install git+https://github.com/salehauwal/keymesh-audit.git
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
