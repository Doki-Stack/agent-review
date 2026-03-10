# agent-review — High-Level Design

## Overview

The Review Agent performs pre-flight validation on infrastructure plans before they reach the HITL gate. It acts as an automated safety check.

## Architecture

```
agent-review/
├── src/
│   └── review/
│       ├── __init__.py
│       ├── main.py            # FastAPI entry point
│       ├── graph.py           # LangGraph graph
│       ├── nodes/
│       │   ├── validate.py    # Policy validation
│       │   ├── detect.py      # Destructive operation detection
│       │   ├── classify.py    # Blast radius classification
│       │   └── assess.py      # Risk assessment generation
│       ├── rules/             # Detection rules and patterns
│       ├── state.py
│       └── config.py
├── tests/
├── pyproject.toml
├── Dockerfile
└── openapi.yaml
```

## Risk Classification

| Level | Criteria | Action |
|-------|----------|--------|
| Low | <10 resources, no destructive ops | Single approver |
| Medium | 10-50 resources or minor changes | Single approver with warning |
| High | >50 resources or prod environment | Flag for attention |
| Critical | IAM, VPC, security groups, DB deletion | May require multi-approver (EE) |

## Dependencies

| Dependency | Type |
|-----------|------|
| `shared-python` | Python library |
| Policy MCP | HTTP (evaluate-policy) |
