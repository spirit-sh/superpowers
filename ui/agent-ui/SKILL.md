---
name: agent-ui
description: "React/Next.js agent component from ui.inference.sh with runtime, tools, streaming, approvals and widgets. Capabilities: drop-in agent, human-in-the-loop, browser-side tools, form filling. Use for: AI chat interfaces, agentic UIs, SaaS copilots, assistants. Triggers: agent component, agent ui, chat agent, shadcn agent, react agent, agentic ui, ai assistant ui, copilot ui, inference ui, human in the loop"
---

> Install the belt CLI skill: `npx skills add belt-sh/cli`

# Agent Component

Add the [ui.inference.sh](https://ui.inference.sh) agent component to a React/Next.js app.

![Agent Component](https://cloud.inference.sh/app/files/u/4mg21r6ta37mpaz6ktzwtt8krr/01kgvftp7hb8wby7z66fvs9asd.jpeg)

## Procedure

1. Install the component and the SDK:
   ```bash
   npx shadcn@latest add https://ui.inference.sh/r/agent.json
   npm install @inferencesh/sdk
   ```
2. Add the proxy route in `app/api/inference/proxy/route.ts`:
   ```typescript
   import { route } from '@inferencesh/sdk/proxy/nextjs';
   export const { GET, POST, PUT } = route;
   ```
3. Set the key in `.env.local`: `INFERENCE_API_KEY=inf_...`
4. Render the component:
   ```tsx
   import { Agent } from "@/registry/blocks/agent/agent"

   export default function Page() {
     return <Agent proxyUrl="/api/inference/proxy" agentConfig={{
       core_app: { ref: 'anthropic/claude-haiku-5-5@latest' },
       description: 'a helpful ai assistant',
       system_prompt: 'you are helpful.',
     }} />
   }
   ```
5. Optional, browser-side tools for form filling:
   ```tsx
   import { createScopedTools } from "./blocks/agent/lib/client-tools"

   const formRef = useRef<HTMLFormElement>(null)
   const scopedTools = createScopedTools(formRef)

   <Agent proxyUrl="/api/inference/proxy" config={{
     core_app: { ref: 'anthropic/claude-haiku-5-5@latest' },
     tools: scopedTools,
     system_prompt: 'You can fill forms using scan_ui and fill_field tools.',
   }} />
   ```

## Reference

Features: runtime (no backend logic), tool lifecycle (pending, progress, approval, results), approval flows, JSON widgets from agent replies, token streaming, browser-side tools.

Props: `proxyUrl` (string, proxy endpoint), `name` (string, optional), `config` (AgentConfig), `allowFiles` (boolean, file uploads), `allowImages` (boolean, image uploads).

## Related skills

```bash
npx skills add spirit-sh/superpowers@chat-ui
npx skills add spirit-sh/superpowers@widgets-ui
npx skills add spirit-sh/superpowers@tools-ui
```

Docs: https://ui.inference.sh/blocks/agent, https://inference.sh/docs/agents/overview, https://inference.sh/docs/api/agent/overview, https://inference.sh/docs/runtime/human-in-the-loop, https://inference.sh/blog/ux/generative-ui, https://inference.sh/blog/ux/agent-ux-patterns
