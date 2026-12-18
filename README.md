# MatrixBound — Case Study Demos

I’m Stefan Somin. This public edition of MatrixBound shows how I test security rules for APIs and AI-agent tools. It includes a runnable FastMCP demo and five case studies based on recorded results.

## Start with FastMCP

The server checks read permission before running a tool. A reader gets a note and the tool runs once. A guest gets an error and the tool runs zero times.

[Run the demo](https://github.com/Keedz1Off/fastmcp-case-demo) · [Read the Python tests](https://github.com/Keedz1Off/fastmcp-case-demo/blob/main/test_demo.py) · [See the passing CI run](https://github.com/Keedz1Off/fastmcp-case-demo/actions/runs/50324066469)

## Workflow

```mermaid
flowchart LR
    Rule["Security rule"] --> Cases["Allowed and denied cases"]
    Cases --> Tests["Run tests"]
    Tests --> Effects["Check response and effects"]
    Effects --> Result["Record the result"]
```

I define what the client should receive and which actions the application may take. The test checks both.

## Case studies

- **FastMCP / MCP Python SDK.** I compared the original SDK with an upstream proposal. The original client was still waiting at the two-second cutoff. The proposal delivered the expected error within that window. [FastMCP case study](https://github.com/Keedz1Off/fastmcp-case-demo#case-study)
- **Browser Use.** I compared a browser tool's reported navigation block with the request log from a receiver I controlled. [Browser Use case study](https://github.com/Keedz1Off/browser-use-case-demo)
- **LangGraph integration.** I found three state consistency failures in a synthetic approval service built with LangGraph. [LangGraph case study](https://github.com/Keedz1Off/langgraph-integration-demo)
- **Learn with GenAI.** The application retained resources after failures. I used nine regression tests to check a local cleanup change. [Resource lifecycle case study](https://github.com/Keedz1Off/genai-lifecycle-demo)
- **FastAPI.** Ten baseline tests passed. The same suite detected all five deliberately seeded faults in the test app. [Mutation benchmark](https://github.com/Keedz1Off/fastapi-mutation-demo)

[GitHub profile](https://github.com/Keedz1Off) · [Email](mailto:keedzyone@gmail.com)

## Credits

The boundary-matrix presentation was influenced by Sera5imSec's EKS reference. [EKS boundary matrix](https://github.com/Sera5imSec/eks-boundary-matrix-ci)
