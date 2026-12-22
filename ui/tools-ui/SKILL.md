---
name: tools-ui
description: "React/Next.js components from ui.inference.sh for the tool call lifecycle: pending, progress, approval required, results. Capabilities: tool status, progress indicators, approval flows, results display. Use for: showing agent tool calls, human-in-the-loop approvals, tool output. Triggers: tool ui, tool calls, tool status, tool approval, tool results, agent tools, mcp tools ui, function calling ui, tool lifecycle, tool pending"
---

> Install the belt CLI skill: `npx skills add belt-sh/cli`

# Tool UI Components

Show agent tool calls, approvals and results with [ui.inference.sh](https://ui.inference.sh) components.

![Tool UI Components](https://cloud.inference.sh/app/files/u/4mg21r6ta37mpaz6ktzwtt8krr/01kgjw8atdxgkrsr8a2t5peq7b.jpeg)

## Procedure

1. Install: `npx shadcn@latest add https://ui.inference.sh/r/tools.json`
2. Pick the component by state:
   ```tsx
   import { ToolCall, ToolResult, ToolApproval } from "@/registry/blocks/tools"

   function ToolDisplay({ tool }) {
     if (tool.status === 'approval') {
       return <ToolApproval name={tool.name} args={tool.args} onApprove={tool.approve} onDeny={tool.deny} />
     }
     if (tool.result) {
       return <ToolResult name={tool.name} result={tool.result} status={tool.status} />
     }
     return <ToolCall name={tool.name} args={tool.args} status={tool.status} />
   }
   ```
3. Optional: style with `className`, e.g. `"border-blue-500"`.
4. The Agent component handles the lifecycle. `requiresApproval: true` enables approval:
   ```tsx
   import { Agent } from "@/registry/blocks/agent/agent"

   <Agent
     proxyUrl="/api/inference/proxy"
     config={{
       core_app: { ref: 'anthropic/claude-sonnet-5-5@latest' },
       tools: [{ name: 'search_web', description: 'Search the web',
         parameters: { query: { type: 'string' } }, requiresApproval: true }],
     }}
   />
   ```

## Reference

| Component | Import path | Props |
|---|---|---|
| `ToolCall` | `@/registry/blocks/tools/tool-call` | `name`, `args`, `status`, `className` |
| `ToolResult` | `@/registry/blocks/tools/tool-result` | `name`, `result`, `status` |
| `ToolApproval` | `@/registry/blocks/tools/tool-approval` | `name`, `args`, `onApprove`, `onDeny` |

States: `pending`, `running`, `approval` (needs a human), `success`, `error`.

Icons from the tool name: `search*`/`find*` Search, `read*`/`get*` File, `write*`/`create*` Pencil, `delete*`/`remove*` Trash, `send*`/`email*` Mail, other Wrench.

## Related skills

```bash
npx skills add spirit-sh/superpowers@agent-ui
npx skills add spirit-sh/superpowers@chat-ui
npx skills add spirit-sh/superpowers@widgets-ui
```

Docs: [Adding Tools to Agents](https://inference.sh/docs/agents/adding-tools), [Human-in-the-Loop](https://inference.sh/docs/runtime/human-in-the-loop), [Tool Approval Gates](https://inference.sh/blog/tools/approval-gates), [ui.inference.sh/blocks/tools](https://ui.inference.sh/blocks/tools).
