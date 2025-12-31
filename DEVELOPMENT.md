# Open LLM Council - Development Guide

## Getting Started

### Prerequisites

- Node.js 18.x or higher
- VS Code 1.85.0 or higher
- GitHub Copilot subscription

### Setup

```bash
# Clone repository
git clone https://github.com/ChetanJain281/llm-council.git
cd llm-council

# Install dependencies
npm install

# Compile TypeScript
npm run compile
```

## Development Workflow

### Running in Development Mode

1. Open project in VS Code
2. Press `F5` to launch Extension Development Host
3. The extension will be loaded in the new VS Code window
4. Test using `@council` in Copilot Chat or click the sidebar icon

### Watch Mode

For continuous compilation during development:

```bash
npm run watch
```

### Testing

Test the extension by:

1. Opening Copilot Chat (`Ctrl+Shift+I`)
2. Using `@council <your question>`
3. Trying different commands:
   - `@council /quick How to use React hooks?`
   - `@council /debate What's the best state management?`
   - `@council /models`

### Debugging

1. Set breakpoints in TypeScript files
2. Press `F5` to launch in debug mode
3. Use VS Code debugger to step through code
4. Check "Open LLM Council" output channel for logs

## Project Structure

```
llm_council/
├── src/
│   ├── extension.ts              # Entry point
│   ├── chatParticipant.ts        # @council handler
│   ├── councilService.ts         # Core logic
│   ├── models/
│   │   ├── types.ts              # TypeScript interfaces
│   │   └── modelRegistry.ts      # Model definitions
│   ├── services/
│   │   ├── copilotService.ts     # Copilot API wrapper
│   │   └── configService.ts      # Settings management
│   ├── utils/
│   │   └── logger.ts             # Logging
│   └── webview/
│       └── webviewProvider.ts    # Sidebar UI
├── media/                        # Icons and assets
├── dist/                         # Compiled output (webpack)
└── out/                          # Compiled output (tsc)
```

## Key Components

### 1. Extension Activation (`extension.ts`)

- Registers chat participant
- Registers webview provider
- Registers commands
- Checks Copilot status

### 2. Chat Participant (`chatParticipant.ts`)

- Handles `@council` requests
- Parses commands (/quick, /debate, /models)
- Streams responses to chat

### 3. Council Service (`councilService.ts`)

- Orchestrates multi-model queries
- Implements 3-stage deliberation
- Handles parallel requests
- Manages streaming

### 4. Copilot Service (`services/copilotService.ts`)

- Wraps VS Code Language Model API
- Sends requests to Copilot models
- Handles model discovery

### 5. Webview Provider (`webview/webviewProvider.ts`)

- Creates sidebar UI
- Handles user interactions
- Displays results

## Building for Production

### Compile and Bundle

```bash
# Production build (minified, optimized)
npm run package

# Create VSIX package
npm run package:vsix
```

This creates `open-llm-council-2.0.2.vsix`

### Local Installation

```bash
code --install-extension open-llm-council-2.0.2.vsix
```

## Publishing

### To VS Code Marketplace

1. Get Personal Access Token from Azure DevOps
2. Install vsce: `npm install -g @vscode/vsce`
3. Login: `vsce login ChetanJain281`
4. Publish: `vsce publish`

### To GitHub Releases

GitHub Actions automatically creates releases when you push a tag:

```bash
git tag v2.0.2
git push origin v2.0.2
```

## Configuration

Extension settings are defined in `package.json` under `contributes.configuration`:

- `council.size`: Council size (minimal/standard/extended)
- `council.member1-4`: Specific models to use
- `council.chairmanModel`: Model for synthesis
- `council.enableDebateMode`: Enable peer review
- `council.streamResponses`: Stream responses in real-time

## API Usage

### GitHub Copilot Language Model API

```typescript
// Get available models
const models = await vscode.lm.selectChatModels();

// Send request
const response = await model.sendRequest(
  [vscode.LanguageModelChatMessage.User(query)],
  {}
);

// Stream response
for await (const chunk of response.text) {
  stream.markdown(chunk);
}
```

## Common Development Tasks

### Add a New Model

Edit `src/models/modelRegistry.ts`:

```typescript
export const KNOWN_MODELS: ModelInfo[] = [
  // ... existing models
  {
    id: 'new-model-id',
    name: 'New Model Name',
    description: 'Description',
    vendor: 'vendor-name'
  }
];
```

### Add a New Command

1. Add to `package.json` under `chatParticipants[0].commands`
2. Handle in `src/chatParticipant.ts` in `parseCommand()`

### Modify Synthesis Prompt

Edit `buildSynthesisPrompt()` in `src/councilService.ts`

### Change UI

Edit HTML/CSS/JS in `src/webview/webviewProvider.ts` in `getHtmlContent()`

## Troubleshooting

### Extension doesn't activate

- Check VS Code version (must be 1.85.0+)
- Check "Open LLM Council" output channel for errors
- Reload window: `Ctrl+Shift+P` → "Developer: Reload Window"

### Copilot models not available

- Ensure GitHub Copilot Chat extension is installed
- Check you're signed into GitHub
- Verify subscription is active

### Build errors

```bash
# Clean and rebuild
rm -rf node_modules dist out
npm install
npm run compile
```

## Best Practices

1. **Logging**: Use `logger.info/error/warn()` for debugging
2. **Error Handling**: Always wrap async calls in try-catch
3. **Streaming**: Always stream responses for better UX
4. **Configuration**: Use `configService` to access settings
5. **Cancellation**: Respect `CancellationToken` in long-running operations

## Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/my-feature`
3. Make changes and test thoroughly
4. Commit: `git commit -m 'Add my feature'`
5. Push: `git push origin feature/my-feature`
6. Open Pull Request

## Resources

- [VS Code Extension API](https://code.visualstudio.com/api)
- [GitHub Copilot Chat API](https://code.visualstudio.com/api/extension-guides/chat)
- [Language Model API](https://code.visualstudio.com/api/references/vscode-api#lm)
- [Webview API](https://code.visualstudio.com/api/extension-guides/webview)

## License

MIT License - see [LICENSE](LICENSE) file
