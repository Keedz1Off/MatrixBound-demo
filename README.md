# MatrixBound Demo

MatrixBound is Stefan Somin's approach to testing security rules in APIs and AI agents. These case studies show the expected behavior, what was observed, and how far the result applies.

```mermaid
flowchart LR
    R["Security rule"] --> C["Test case"]
    C --> O["Observed response and effect"]
    O --> V["Result"]
```

## Start with FastMCP

When a server rejects a tool call, the client should receive an error. In the recorded comparison, the original client was still waiting at the two-second cutoff. With the proposed upstream fix, it received the expected error within that window.

[Read the FastMCP case](https://github.com/Keedz1Off/fastmcp-case-demo)

## Case studies

- [Browser Use](https://github.com/Keedz1Off/browser-use-case-demo) — a reported navigation block compared with independent network evidence.
- [LangGraph integration](https://github.com/Keedz1Off/langgraph-integration-demo) — access and state consistency in a synthetic host application.
- [Learn with GenAI](https://github.com/Keedz1Off/genai-lifecycle-demo) — resource cleanup after request failures.
- [FastAPI mutation benchmark](https://github.com/Keedz1Off/fastapi-mutation-demo) — how a regression suite responded to five deliberate faults.

The boundary-matrix presentation was influenced by [Sera5imSec's EKS reference](https://github.com/Sera5imSec/eks-boundary-matrix-ci).
