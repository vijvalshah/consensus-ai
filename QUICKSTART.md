# Quick Start Guide - Open LLM Council

## Installation

### Option 1: From Cloned Repository (Recommended for Development)

```bash
# 1. Clone the repository
git clone https://github.com/ChetanJain281/llm-council.git
cd llm-council

# 2. Install dependencies
npm install

# 3. Compile the extension
npm run compile

# 4. Install in VS Code
code --install-extension open-llm-council-2.0.2.vsix
```

### Option 2: VS Code Marketplace (When Published)

1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search for "Open LLM Council"
4. Click Install

## Prerequisites

✅ **Required:**
- VS Code 1.85.0 or higher
- GitHub Copilot subscription (Free, Pro, Business, or Enterprise)
- GitHub Copilot Chat extension installed

## First Time Setup

1. **Install GitHub Copilot Chat** (if not already installed):
   - Open Extensions (Ctrl+Shift+X)
   - Search for "GitHub Copilot Chat"
   - Click Install
   - Sign in to your GitHub account

2. **Verify Copilot is Working**:
   - Press Ctrl+Shift+I to open Copilot Chat
   - Type a simple question to verify it works
   - You should see responses from Copilot

3. **Test Open LLM Council**:
   - In Copilot Chat, type: `@council /models`
   - You should see a list of available models

## Usage Examples

### Basic Query

```
@council What's the best way to handle async errors in JavaScript?
```

### Quick Mode (Fewer Models, Faster)

```
@council /quick How do I center a div in CSS?
```

### Debate Mode (Full Deliberation with Peer Review)

```
@council /debate Should I use Redux or Context API for state management?
```

### List Available Models

```
@council /models
```

## Using the Sidebar Panel

1. Click the 🏛️ **Open LLM Council** icon in the Activity Bar (left sidebar)
2. Type your question in the text area
3. Click one of the buttons:
   - **🏛️ Ask Council** - Standard deliberation with all configured models
   - **⚡ Quick Mode** - Fast mode with minimal models
   - **🗣️ Debate Mode** - Full deliberation with peer review

4. Watch as responses stream in real-time

## Configuration

### Changing Council Size

1. Open Settings (Ctrl+,)
2. Search for "council"
3. Change "Council: Size" to:
   - **minimal** - 2 models (fastest)
   - **standard** - 3 models (balanced) - DEFAULT
   - **extended** - 4 models (most comprehensive)

### Choosing Specific Models

1. In Settings, find:
   - `Council: Member1` - First model (default: gpt-4)
   - `Council: Member2` - Second model (default: gpt-4o)
   - `Council: Member3` - Third model (default: claude-3.5-sonnet)
   - `Council: Member4` - Fourth model (default: gemini-1.5-pro)

2. Type the model ID you want to use

### Enabling Debate Mode by Default

1. In Settings, find "Council: Enable Debate Mode"
2. Check the box to enable peer review for all queries

### Changing Chairman Model

1. In Settings, find "Council: Chairman Model"
2. Choose which model synthesizes the final answer

## Common Use Cases

### 1. Architecture Decisions

```
@council /debate Should I use microservices or monolith for my startup?
```

Multiple perspectives help you make informed architectural decisions.

### 2. Code Reviews

```
@council Review this function for best practices and potential issues:
[paste your code]
```

Get feedback from multiple AI perspectives.

### 3. Learning Concepts

```
@council Explain React hooks with examples
```

Get comprehensive explanations combining different teaching approaches.

### 4. Debugging Complex Issues

```
@council Why might this code cause a memory leak?
[paste your code]
```

Different models might catch different issues.

### 5. Technology Comparisons

```
@council /debate Compare PostgreSQL vs MongoDB for an e-commerce app
```

Get balanced perspectives on technology choices.

## Troubleshooting

### "GitHub Copilot Not Ready" Message

**Solution:**
1. Check if Copilot Chat extension is installed
2. Make sure you're signed into GitHub
3. Verify your subscription at https://github.com/settings/copilot
4. Try reloading VS Code (Ctrl+Shift+P → "Developer: Reload Window")

### Extension Not Appearing

**Solution:**
1. Check if extension is enabled: Extensions → Search "council" → Make sure it's enabled
2. Reload VS Code
3. Check for errors: Help → Toggle Developer Tools → Console tab

### No Models Available

**Solution:**
1. Ensure GitHub Copilot Chat is up to date
2. Sign out and sign back in to GitHub
3. Run: `@council /models` to verify available models

### Responses Are Slow

**Tips:**
- Use `/quick` mode for faster responses
- Reduce council size in settings (set to "minimal")
- Check your internet connection

### Webview Panel Not Loading

**Solution:**
1. Click the 🔄 Refresh button in the panel header
2. Run command: "Open LLM Council: Refresh Settings"
3. Close and reopen the panel

## Tips for Best Results

### 1. Be Specific
❌ "How to code?"
✅ "How to implement JWT authentication in Express.js?"

### 2. Use Debate Mode for Complex Decisions
For architecture, design patterns, or technology choices, use `/debate` to get peer review.

### 3. Adjust Council Size Based on Need
- Quick questions → `/quick`
- Important decisions → extended council size + debate mode

### 4. Review Individual Responses
Each model's response is shown separately. Sometimes one model has the perfect solution.

### 5. Iterate on Responses
If the synthesis isn't perfect, ask follow-up questions with more context.

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open Copilot Chat | Ctrl+Shift+I |
| Focus Sidebar | Click Activity Bar icon |
| Submit Query (in webview) | Ctrl+Enter |

## Advanced Configuration

### Custom Model Selection

Edit settings.json directly:

```json
{
  "council.size": "extended",
  "council.member1": "gpt-4",
  "council.member2": "claude-3.5-sonnet",
  "council.member3": "gemini-1.5-pro",
  "council.member4": "gpt-4o",
  "council.chairmanModel": "gpt-4",
  "council.enableDebateMode": false,
  "council.streamResponses": true
}
```

## Getting Help

- **Issues**: https://github.com/ChetanJain281/llm-council/issues
- **Documentation**: Check ARCHITECTURE.md and DEVELOPMENT.md
- **Logs**: View → Output → Select "Open LLM Council"

## Next Steps

1. ✅ Install and verify Copilot is working
2. ✅ Try a simple query: `@council Hello`
3. ✅ Test different modes: `/quick`, `/debate`
4. ✅ Adjust settings to your preference
5. ✅ Use for real development questions!

---

**Happy Deliberating! 🏛️**
