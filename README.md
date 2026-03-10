# agent-review

Review Agent for the Doki Stack platform. Performs pre-flight validation on terraform plans before they reach the HITL approval gate. Assesses risk, detects destructive operations, and flags policy violations.

## Purpose

The Review Agent validates every terraform plan before it is presented for human approval. It checks for destructive operations, evaluates blast radius, and produces a risk assessment (low/medium/high/critical). Plans that violate critical policies are blocked outright.

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.12+ |
| Agent Framework | LangGraph |
| API | FastAPI |
| Shared Library | doki-shared |

## Key Behaviors

- Validates terraform plan output against policies from Policy MCP
- Detects destructive operations: destroy, security group changes, IAM modifications, DB deletions
- Classifies blast radius: low (<10 resources), medium (10-50), high (>50 or prod), critical (IAM, VPC)
- Produces risk assessment with detailed findings
- Blocks plans that violate critical policies (fail-closed)

## Implementation Phase

**Phase 2** (Weeks 19-22) — Built after the Orchestrator and Automation agents.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
