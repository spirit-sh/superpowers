---
name: chat-ui
description: "Chat UI blocks for React/Next.js from ui.inference.sh. Blocks: container, messages, input, typing indicators, avatars. Functions: chat interfaces, message lists, input handling, streaming. Use for: custom chat UIs, messaging interfaces, AI assistants. Triggers: chat ui, chat component, message list, chat input, shadcn chat, react chat, chat interface, messaging ui, conversation ui, chat building blocks"
---

> Install the belt CLI skill: `npx skills add belt-sh/cli`

# Chat UI Components

Build a chat interface from the [ui.inference.sh](https://ui.inference.sh) chat blocks.

## Requirements

- React/Next.js project with shadcn, Tailwind CSS.
- Install the blocks: `npx shadcn@latest add https://ui.inference.sh/r/chat.json`

## Procedure

1. Put messages, the typing indicator and the input inside `ChatContainer`.
2. While the reply loads, show `TypingIndicator` and disable `ChatInput`.
```tsx
import { ChatContainer, ChatMessage, ChatInput, TypingIndicator } from "@/registry/blocks/chat"

export function Chat() {
  const [messages, setMessages] = useState([])
  const [isLoading, setIsLoading] = useState(false)

  const handleSend = async (content: string) => {
    setMessages(prev => [...prev, { role: 'user', content }])
    setIsLoading(true)
    setIsLoading(false)
  }

  return (
    <ChatContainer>
      {messages.map((msg, i) => <ChatMessage key={i} role={msg.role} content={msg.content} />)}
      {isLoading && <TypingIndicator />}
      <ChatInput onSubmit={handleSend} placeholder="Type a message..." disabled={isLoading} />
    </ChatContainer>
  )
}
```

## Reference

| Component | Import path | Props |
|---|---|---|
| `ChatContainer` | `@/registry/blocks/chat/chat-container` | children |
| `ChatMessage` | `@/registry/blocks/chat/chat-message` | `role`, `content`, `className` |
| `ChatInput` | `@/registry/blocks/chat/chat-input` | `onSubmit`, `placeholder`, `disabled` |
| `TypingIndicator` | `@/registry/blocks/chat/typing-indicator` | - |

`role` values: `user` (right), `assistant` (left), `system` (center).

Styling uses Tailwind and shadcn/ui tokens. Example: `<ChatMessage role="assistant" content="Hi!" className="bg-muted" />`.

Docs: [Chatting with agents](https://inference.sh/docs/agents/chatting), [Agent UX patterns](https://inference.sh/blog/ux/agent-ux-patterns), [Real-time streaming](https://inference.sh/blog/observability/streaming), [component docs](https://ui.inference.sh/blocks/chat).

## Related skills

```bash
npx skills add spirit-sh/superpowers@agent-ui      # full agent component (recommended)
npx skills add spirit-sh/superpowers@widgets-ui    # declarative widgets
npx skills add spirit-sh/superpowers@markdown-ui   # markdown rendering
```
