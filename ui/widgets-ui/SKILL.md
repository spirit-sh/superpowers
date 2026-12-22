---
name: widgets-ui
description: "Render declarative UI widgets from JSON in React/Next.js with ui.inference.sh. Turns structured agent responses into interactive UI. Widgets: forms, buttons, cards, layouts, inputs, selects, checkboxes. Use for: agent-generated UIs, dynamic forms, data display, interactive cards. Triggers: widgets, declarative ui, json ui, widget renderer, agent widgets, dynamic ui, form widgets, card widgets, shadcn widgets, structured output ui"
---

> Install the belt CLI skill: `npx skills add belt-sh/cli`

# Widget Renderer

Render UI from JSON widget definitions with the [ui.inference.sh](https://ui.inference.sh) widget block.

## Requirements

- React/Next.js project with shadcn.
- Install the block: `npx shadcn@latest add https://ui.inference.sh/r/widgets.json`

## Procedure

1. Import the renderer and types:
   ```tsx
   import { WidgetRenderer } from "@/registry/blocks/widgets/widget-renderer"
   import type { Widget, WidgetAction } from "@/registry/blocks/widgets/types"
   ```
2. Define a widget. The root has `type: 'ui'`, optional `title`, and `children`. Set `asForm: true` to collect input values.
   ```tsx
   const form: Widget = {
     type: 'ui', title: 'Contact Form', asForm: true,
     children: [{ type: 'col', gap: 3, children: [
       { type: 'input', name: 'email', placeholder: 'Email' },
       { type: 'textarea', name: 'message', placeholder: 'Message' },
       { type: 'button', label: 'Send', variant: 'default', onClickAction: { type: 'submit' } },
     ]}],
   }
   ```
3. Render it and handle actions:
   ```tsx
   const handleAction = (action: WidgetAction, formData?: WidgetFormData) => {
     switch (action.type) {
       case 'submit': console.log('Form data:', formData); break
       case 'click': console.log('Button clicked'); break
     }
   }

   <WidgetRenderer widget={form} onAction={handleAction} />
   ```

## Reference

### Widget types
```json
{ "type": "row", "gap": 2, "children": [...] }
{ "type": "col", "gap": 2, "children": [...] }
{ "type": "box", "background": "gradient-ocean", "padding": 4, "radius": "lg", "children": [...] }

{ "type": "title", "value": "Heading", "size": "2xl", "weight": "bold" }
{ "type": "text", "value": "Body text", "variant": "bold" }
{ "type": "caption", "value": "Small text" }
{ "type": "label", "value": "Field label", "fieldName": "email" }

{ "type": "button", "label": "Submit", "variant": "default", "onClickAction": { "type": "submit" } }
{ "type": "input", "name": "email", "placeholder": "Enter email" }
{ "type": "textarea", "name": "message", "placeholder": "Your message" }
{ "type": "select", "name": "plan", "options": [{ "value": "pro", "label": "Pro" }] }
{ "type": "checkbox", "name": "agree", "label": "I agree", "defaultChecked": false }

{ "type": "badge", "label": "New", "variant": "secondary" }
{ "type": "icon", "iconName": "check", "size": "lg" }
{ "type": "image", "src": "https://...", "alt": "Image", "width": 100, "height": 100 }
{ "type": "divider" }
```
`row` also takes `justify` (for example `'between'`). `col` also takes `align` (for example `'end'`). Example card: `box` with `gradient-ocean` > `row` justify between > `col` (caption + title `SFO`), `icon` `plane`, `col` align end (caption + title `JFK`).

### Gradients (`box.background`)
`gradient-ocean` (blue-teal), `gradient-sunset` (orange-pink), `gradient-purple`, `gradient-cool` (cool blue), `gradient-midnight` (dark blue).

Docs: [Widgets overview](https://inference.sh/docs/agents/widgets/overview), [Widget schema](https://inference.sh/docs/agents/widgets/schema), [Agents that generate UI](https://inference.sh/blog/ux/generative-ui), [component docs](https://ui.inference.sh/blocks/widgets).

## Related skills

```bash
npx skills add spirit-sh/superpowers@agent-ui   # full agent component
npx skills add spirit-sh/superpowers@chat-ui    # chat blocks
npx skills add spirit-sh/superpowers@tools-ui   # tool UI
```
