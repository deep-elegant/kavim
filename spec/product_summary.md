# Kavim Product Summary

Last updated: 2025-11-25

## What is Kavim?

Kavim is an open-source desktop application for visual brainstorming and collaborative thinking. It provides an infinite canvas where users can sketch ideas, create prompts for AI models, and work together with others in real time — all while keeping their data private and stored locally.

Unlike linear chat interfaces, Kavim enables non-linear, visual exploration of ideas. Users can branch conversations, connect thoughts spatially, and see their entire thinking process laid out on a canvas.

## Who is it for?

Kavim is designed for:

- **Creative professionals and designers** who want a visual space for brainstorming and ideation
- **Teams and collaborators** who need to think together in real time without relying on cloud services
- **Privacy-conscious users** who want full control over their data and AI interactions
- **AI enthusiasts** who already subscribe to AI services and want to use their existing API keys
- **Educators and students** who benefit from visual learning and collaborative exploration

## Core Concepts

### Infinite Canvas

The workspace is an unlimited, zoomable surface where users can place and arrange various types of nodes. This supports spatial thinking and allows ideas to be organized visually rather than chronologically.

### Local-First Architecture

All project data is stored on the user's device. There is no cloud storage or central server for content. This design ensures privacy and gives users full ownership of their work.

### Bring Your Own AI

Kavim does not bundle or resell AI services. Instead, users connect their own API keys from providers they already use (OpenAI, Anthropic, Google, DeepSeek, Grok) or through gateways like OpenRouter. This means no additional AI subscriptions and full control over which models process your data.

### Peer-to-Peer Collaboration

Real-time collaboration happens directly between users via WebRTC, without routing data through a central server. Users manually exchange connection credentials to establish a session, ensuring content never passes through third-party infrastructure.

## Main Features

### Collaboration and Canvas

- **Real-time multiplayer editing**: Multiple users can work on the same canvas simultaneously. Changes sync instantly via peer-to-peer connections.
- **Remote presence indicators**: See where collaborators are working through live cursors and selection highlights.
- **Node types**: The canvas supports sticky notes, text blocks, shapes, frames (containers), images, YouTube video embeds, and AI prompt nodes.
- **Frames**: Group related content inside frame containers that move together and help organize complex boards.
- **Editable edges**: Connect nodes with customizable arrows and lines to show relationships between ideas.
- **Drag-to-create tools**: Select a tool and draw on the canvas to create nodes of a specific size and position.

### AI Features

- **AI prompt nodes**: Create special nodes that accept a text prompt, select a model, and generate a response directly on the canvas.
- **Multiple model support**: Choose from models including DeepSeek, GPT-4o/GPT-5, Gemini 2.5, Claude Sonnet/Haiku, and Grok 4.
- **Image attachments**: Attach images to prompts for models that support vision capabilities.
- **Branch conversations**: Split an AI conversation into new nodes to explore alternative directions without losing the original thread.
- **Regenerate and continue**: Re-run a prompt with a different model or continue the conversation from any point.
- **Gateway support**: Use OpenRouter to access multiple providers with a single API key.

### Privacy and Local-First

- **Local storage**: Projects are saved as `.pak` files on the user's device. No data is uploaded to Kavim servers.
- **Direct AI communication**: When generating AI responses, data goes only to the selected model provider — nowhere else.
- **Analytics consent**: Users explicitly choose whether to share anonymous usage analytics. The app respects operating system Do Not Track preferences.
- **Transparent preferences**: Analytics settings are stored in a readable file (`~/.kavim-analytics.json`) that users can inspect or delete.

### Notable Tools

#### Linear History Panel

The Linear History drawer shows the conversational path leading to any selected AI node. Users can:
- Review the full context that produced a given response
- Understand how a conversation branched
- Send follow-up prompts directly from the history view

#### Draft Auto-Save and Recovery

- Unsaved work is automatically preserved as drafts
- On startup, the app offers to recover any in-progress drafts
- Users can switch between draft mode (auto-saved) and file mode (saved to a specific location)

#### Keyboard Shortcuts and Undo/Redo

- Standard keyboard shortcuts for common actions (copy, paste, undo, redo)
- Undo/redo system tracks structural changes (adding/removing nodes and edges)
- Node drag operations are batched into single undoable actions

#### Settings and API Key Management

- Dedicated settings modal for entering API keys per provider
- Gateway configuration for services like OpenRouter, including optional HTTP headers
- Keys are stored locally via Electron's secure storage

## How it Works

Kavim is built as an Electron desktop application using React, React Flow for the canvas, and Yjs for conflict-free replicated data types (CRDTs).

- **Electron**: Provides cross-platform desktop packaging (Windows, macOS, Linux) and secure local storage.
- **React Flow**: Powers the infinite canvas with pan, zoom, and node/edge management.
- **Yjs**: Enables real-time collaborative editing through CRDTs that automatically merge concurrent changes.
- **WebRTC**: Establishes direct peer-to-peer connections for collaboration without a signaling server.
- **Provider APIs**: AI requests go directly from the app to the selected provider's API endpoint using the user's credentials.

When collaborating, users exchange Session Description Protocol (SDP) offers and ICE candidates manually. Once connected, Yjs document updates flow over a WebRTC data channel, keeping both canvases in sync.

## Key Differentiators

| Aspect | Kavim | Typical AI Chat Apps |
|--------|-------|---------------------|
| Data storage | Local files only | Cloud-based |
| AI billing | User's own API keys | Subscription or per-message fees |
| Collaboration | Peer-to-peer, no server | Central server relays |
| Thinking model | Visual, non-linear canvas | Linear chat threads |
| Privacy | Content never reaches vendor servers | Varies by vendor |
| Open source | Yes (AGPL-3.0) | Rarely |

## Common Use Cases

- **Team brainstorming sessions**: Multiple participants add ideas to a shared canvas, cluster related concepts, and explore directions with AI assistance.
- **Research and exploration**: Gather information, generate summaries with different AI models, and visually organize findings.
- **Content planning**: Map out articles, videos, or projects spatially before writing.
- **Learning and tutoring**: Visualize concepts, ask AI questions, and keep the entire learning journey visible.
- **Personal knowledge management**: Build visual maps of topics, linking ideas and AI-generated insights.

## Philosophy and Design Principles

1. **Privacy by default**: User data belongs to the user. No telemetry, cloud storage, or third-party analytics without explicit consent.

2. **User-controlled AI**: The app is agnostic about which AI service you use. Bring your own keys and choose your own providers.

3. **Visual over linear**: Ideas are rarely linear. A canvas supports the way people actually think — spatially and associatively.

4. **Collaboration without compromise**: Real-time editing should not require trusting a central server with your content.

5. **Open and transparent**: The codebase is open source. Users can inspect, modify, and self-host.

6. **Simple, focused experience**: The interface emphasizes the canvas and the thinking process, avoiding unnecessary features or clutter.
