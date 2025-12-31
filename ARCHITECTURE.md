# Open LLM Council (OLC) - Architecture & Workflow Documentation

## Project Overview

**Purpose**: A VS Code extension that enables multi-model AI deliberation through GitHub Copilot, allowing developers to consult multiple AI models simultaneously and receive synthesized answers.

**Target Users**: Developers with VS Code and GitHub Copilot subscriptions

---

## System Architecture

### High-Level Components

```
┌─────────────────────────────────────────────────────────────┐
│                      VS Code Extension                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Chat       │  │   Webview    │  │   Activity   │      │
│  │ Participant  │  │    Panel     │  │     Bar      │      │
│  │  (@council)  │  │     UI       │  │   Sidebar    │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                  │                  │              │
│         └──────────────────┼──────────────────┘              │
│                            │                                 │
│                    ┌───────▼────────┐                        │
│                    │ Council Service │                       │
│                    │   Orchestrator  │                       │
│                    └───────┬────────┘                        │
│                            │                                 │
│         ┌──────────────────┼──────────────────┐             │
│         │                  │                  │              │
│   ┌─────▼─────┐    ┌──────▼──────┐    ┌─────▼─────┐       │
│   │  Copilot  │    │   Copilot   │    │  Copilot  │       │
│   │ Model 1   │    │   Model 2   │    │  Model 3  │       │
│   │ (GPT-4)   │    │  (Claude)   │    │ (Gemini)  │       │
│   └─────┬─────┘    └──────┬──────┘    └─────┬─────┘       │
│         │                  │                  │              │
│         └──────────────────┼──────────────────┘              │
│                            │                                 │
│                    ┌───────▼────────┐                        │
│                    │   Synthesis    │                        │
│                    │  Model (GPT-4) │                        │
│                    └────────────────┘                        │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Core Workflow - 3-Stage Deliberation Process

### Stage 1: Gather (Parallel Query)

```
User Query: "How should I structure a React app?"
     │
     ▼
Council Service
     │
     ├──────────────┬──────────────┬──────────────┐
     ▼              ▼              ▼              ▼
  Model 1       Model 2       Model 3       Model 4
  (GPT-4)       (Claude)      (Gemini)      (Grok)
     │              │              │              │
     ▼              ▼              ▼              ▼
Response 1     Response 2     Response 3     Response 4
     │              │              │              │
     └──────────────┴──────────────┴──────────────┘
                    │
                    ▼
              Store all responses
```

### Stage 2: Review (Optional - Debate Mode)

```
All Responses Collected
     │
     ▼
Each model reviews OTHER models' responses
     │
     ├──────────────┬──────────────┬──────────────┐
     ▼              ▼              ▼              ▼
Model 1 reviews Model 2 reviews Model 3 reviews Model 4 reviews
2, 3, 4         1, 3, 4         1, 2, 4         1, 2, 3
     │              │              │              │
     ▼              ▼              ▼              ▼
Critique 1     Critique 2     Critique 3     Critique 4
     │              │              │              │
     └──────────────┴──────────────┴──────────────┘
                    │
                    ▼
          Store all critiques
```

### Stage 3: Synthesize (Final Answer)

```
All Responses + Critiques (if debate mode)
     │
     ▼
Chairman Model (configured)
     │
     ▼
Synthesis Prompt:
"Review these responses from multiple AI models:
 - GPT-4 said: ...
 - Claude said: ...
 - Gemini said: ...
 
 Synthesize a comprehensive answer that combines
 the best insights from each perspective."
     │
     ▼
Final Synthesized Answer
     │
     ▼
Display to User
```

---

## File Structure

```
llm_council/
├── src/
│   ├── extension.ts              # Main extension entry point
│   ├── chatParticipant.ts        # @council chat participant handler
│   ├── councilService.ts         # Core orchestration logic
│   ├── webview/
│   │   ├── webviewProvider.ts    # Webview panel provider
│   │   ├── panel.html            # HTML for webview UI
│   │   ├── panel.css             # Styles for webview
│   │   └── panel.js              # Client-side webview logic
│   ├── commands/
│   │   ├── openPanel.ts          # Command to open panel
│   │   └── refreshSettings.ts    # Refresh settings command
│   ├── models/
│   │   ├── types.ts              # TypeScript interfaces
│   │   └── modelRegistry.ts      # Available models list
│   ├── services/
│   │   ├── copilotService.ts     # GitHub Copilot API wrapper
│   │   └── configService.ts      # Settings management
│   └── utils/
│       ├── logger.ts             # Logging utilities
│       └── markdown.ts           # Markdown formatting helpers
├── media/
│   ├── icon.png                  # Extension icon
│   └── sidebar-icon.svg          # Activity bar icon
├── package.json                  # Extension manifest
├── tsconfig.json                 # TypeScript configuration
├── webpack.config.js             # Bundling configuration
├── .vscodeignore                 # Files to exclude from VSIX
├── README.md                     # User-facing documentation
└── CHANGELOG.md                  # Version history
```

---

## Key Technical Components

### 1. Extension Activation (`extension.ts`)

```typescript
export function activate(context: vscode.ExtensionContext) {
  // Register chat participant
  const participant = vscode.chat.createChatParticipant(
    'council', 
    councilHandler
  );
  
  // Register webview provider
  const webviewProvider = new CouncilWebviewProvider(context);
  
  // Register commands
  context.subscriptions.push(
    vscode.commands.registerCommand('council.openPanel', openPanel),
    vscode.commands.registerCommand('council.refresh', refresh)
  );
  
  // Register activity bar view
  vscode.window.registerWebviewViewProvider(
    'councilSidebar',
    webviewProvider
  );
}
```

### 2. Chat Participant Handler (`chatParticipant.ts`)

```typescript
async function councilHandler(
  request: vscode.ChatRequest,
  context: vscode.ChatContext,
  stream: vscode.ChatResponseStream,
  token: vscode.CancellationToken
): Promise<vscode.ChatResult> {
  
  // Parse command (standard, /quick, /debate, /models)
  const command = parseCommand(request.prompt);
  
  if (command === 'models') {
    return showAvailableModels(stream);
  }
  
  // Get configuration
  const config = getCouncilConfig();
  
  // Execute council deliberation
  const councilService = new CouncilService();
  await councilService.deliberate(
    request.prompt,
    config,
    stream,
    token
  );
  
  return { metadata: { command } };
}
```

### 3. Council Service (`councilService.ts`)

**Core Orchestration Logic**:

```typescript
class CouncilService {
  async deliberate(
    query: string,
    config: CouncilConfig,
    stream: ChatResponseStream,
    token: CancellationToken
  ) {
    // Stage 1: Gather
    stream.markdown('🏛️ **Consulting Council Members...**\n\n');
    const responses = await this.gatherResponses(query, config, stream);
    
    // Stage 2: Review (if debate mode)
    if (config.enableDebateMode) {
      stream.markdown('\n💬 **Peer Review Stage...**\n\n');
      const critiques = await this.reviewResponses(responses, stream);
      responses.push(...critiques);
    }
    
    // Stage 3: Synthesize
    stream.markdown('\n⚖️ **Synthesizing Final Answer...**\n\n');
    const finalAnswer = await this.synthesize(
      query,
      responses,
      config.chairmanModel,
      stream
    );
    
    return finalAnswer;
  }
  
  private async gatherResponses(query, config, stream) {
    const models = this.getCouncilModels(config);
    const promises = models.map(model => 
      this.queryModel(model, query, stream)
    );
    return Promise.all(promises);
  }
  
  private async queryModel(model, query, stream) {
    const response = await vscode.lm.sendChatRequest(
      model,
      [{ role: 'user', content: query }],
      {}
    );
    
    // Stream response
    for await (const chunk of response.stream) {
      stream.markdown(chunk);
    }
    
    return response.text;
  }
}
```

### 4. Webview Panel (`webviewProvider.ts`)

**Features**:
- Input field for queries
- Real-time streaming of responses
- Visual display of each model's response
- Synthesis section
- Settings integration

```typescript
class CouncilWebviewProvider {
  resolveWebviewView(webviewView: vscode.WebviewView) {
    webviewView.webview.html = this.getHtmlContent();
    
    // Handle messages from webview
    webviewView.webview.onDidReceiveMessage(async (message) => {
      if (message.type === 'query') {
        await this.handleQuery(message.text, webviewView.webview);
      }
    });
  }
  
  private async handleQuery(query: string, webview: vscode.Webview) {
    const councilService = new CouncilService();
    const config = getCouncilConfig();
    
    // Execute and stream results to webview
    await councilService.deliberate(query, config, {
      markdown: (text) => {
        webview.postMessage({ type: 'response', text });
      }
    });
  }
}
```

---

## Configuration System

### Settings Schema (`package.json`)

```json
{
  "contributes": {
    "configuration": {
      "title": "Open LLM Council",
      "properties": {
        "council.size": {
          "type": "string",
          "enum": ["minimal", "standard", "extended"],
          "default": "standard",
          "description": "Number of models to consult"
        },
        "council.member1": {
          "type": "string",
          "default": "gpt-4",
          "description": "First council member model"
        },
        "council.chairmanModel": {
          "type": "string",
          "default": "gpt-4",
          "description": "Model for final synthesis"
        },
        "council.enableDebateMode": {
          "type": "boolean",
          "default": false,
          "description": "Enable peer review stage"
        },
        "council.streamResponses": {
          "type": "boolean",
          "default": true,
          "description": "Stream responses in real-time"
        }
      }
    }
  }
}
```

---

## GitHub Copilot Integration

### Using Language Models API

```typescript
// Get available models
const models = await vscode.lm.selectChatModels({
  vendor: 'copilot',
  family: 'gpt-4'
});

// Send request
const response = await vscode.lm.sendChatRequest(
  models[0],
  [{ role: 'user', content: 'Your query' }],
  { temperature: 0.7 }
);

// Stream response
for await (const chunk of response.stream) {
  console.log(chunk);
}
```

---

## Commands Implementation

### Command Routing

```typescript
const commandMap = {
  '/quick': { debateMode: false, councilSize: 'minimal' },
  '/debate': { debateMode: true, councilSize: 'standard' },
  '/models': { action: 'listModels' },
  'default': { /* use settings */ }
};
```

---

## Streaming Strategy

**Real-time Updates**:
1. As each model responds, stream its output immediately
2. Show which model is currently responding
3. Display synthesis as it's generated
4. Use markdown formatting for clarity

**Visual Indicators**:
```
🏛️ Consulting Council Members...

🤖 GPT-4 says:
[streaming response...]

🤖 Claude says:
[streaming response...]

⚖️ Synthesizing Final Answer...
[streaming synthesis...]
```

---

## Error Handling

### Scenarios to Handle

1. **GitHub Copilot Not Ready**
   - Check: `vscode.lm.selectChatModels()` returns empty
   - Action: Show error message with retry button

2. **Model Not Available**
   - Fallback to default model
   - Log warning

3. **Request Timeout**
   - Show partial results
   - Allow retry

4. **Stream Interrupted**
   - Save partial state
   - Show "Connection interrupted" message

---

## Distribution Options

### Option 1: VS Code Marketplace (Recommended for Public Use)

**Pros**:
- One-click installation for users
- Automatic updates
- Discoverable by VS Code users
- Professional distribution

**Steps**:
1. Create VSCE account
2. Generate Personal Access Token
3. Package: `vsce package`
4. Publish: `vsce publish`

### Option 2: Direct Installation (Development/Private Use)

**Pros**:
- No marketplace approval needed
- Full control
- Good for testing/internal use

**Steps**:
```bash
# Clone repository
git clone https://github.com/ChetanJain281/llm-council.git
cd llm-council

# Install dependencies
npm install

# Compile
npm run compile

# Install locally
code --install-extension open-llm-council-2.0.0.vsix
```

---

## Development Workflow

### 1. Development
```bash
npm run watch  # Auto-compile on changes
# Press F5 in VS Code to launch Extension Development Host
```

### 2. Testing
- Test chat participant with various queries
- Test webview panel functionality
- Test all commands
- Test configuration changes

### 3. Building
```bash
npm run compile   # TypeScript compilation
npm run lint      # ESLint checks
npm run package   # Webpack bundling
```

### 4. Packaging
```bash
npm run package:vsix  # Creates .vsix file
```

---

## Security Considerations

1. **API Keys**: Extension relies on GitHub Copilot (user already authenticated)
2. **Data Privacy**: All queries go through GitHub Copilot's infrastructure
3. **No External APIs**: Only uses VS Code and GitHub Copilot APIs

---

## Performance Optimization

1. **Parallel Queries**: All models queried simultaneously
2. **Streaming**: Real-time display reduces perceived latency
3. **Caching**: Consider caching model lists
4. **Lazy Loading**: Load webview resources only when needed

---

## Future Enhancements

1. **History**: Save past deliberations
2. **Export**: Export results to markdown files
3. **Custom Prompts**: Allow users to customize synthesis prompts
4. **Model Weights**: Let users weight certain models higher
5. **Voting System**: Models vote on best answer
6. **Context Integration**: Include workspace context in queries

---

## Testing Checklist

- [ ] Chat participant responds to @council
- [ ] /quick command works
- [ ] /debate command enables peer review
- [ ] /models lists available models
- [ ] Webview panel opens and displays results
- [ ] Activity bar icon launches panel
- [ ] Settings are applied correctly
- [ ] Refresh button updates configuration
- [ ] Streaming works in real-time
- [ ] Error messages display correctly
- [ ] Extension works with different Copilot models

---

## Summary

This extension creates a powerful multi-model AI deliberation system integrated into VS Code through GitHub Copilot. The architecture is modular, maintainable, and extensible. The 3-stage process (Gather → Review → Synthesize) provides comprehensive answers by leveraging multiple AI perspectives.

**Key Success Factors**:
- Seamless GitHub Copilot integration
- Clean, intuitive UI
- Real-time streaming for better UX
- Flexible configuration
- Robust error handling
