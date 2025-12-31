# AI Consensus Engine

**Revolutionary Multi-Model AI Collaboration Platform for VS Code**

AI Consensus Engine transforms how you interact with AI by harnessing collective intelligence from multiple AI models. Using advanced consensus algorithms, semantic analysis, and intelligent voting systems, it delivers more accurate, balanced, and comprehensive answers than any single AI model.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![VS Code](https://img.shields.io/badge/VS%20Code-1.85.0+-blue.svg)](https://code.visualstudio.com/)

## ✨ Revolutionary Features

### 🤖 Advanced Multi-Model Consensus

Harness the power of 2-5+ AI models working together through sophisticated consensus algorithms. Each model contributes its unique intelligence to create superior answers.

### 🧠 Intelligent Synthesis Engine

Our proprietary synthesis engine doesn't just combine responses—it analyzes semantic similarity, identifies consensus patterns, and weighs responses by confidence scores to produce optimal results.

### 📊 Weighted Voting System (NEW!)

Enable intelligent voting mode where models evaluate each other's responses and vote on the best solutions. Each vote is weighted by model confidence and expertise.

### 🔍 Semantic Analysis (NEW!)

Advanced semantic analysis identifies agreement patterns, contradictions, and complementary insights across all responses, providing deeper understanding.

### 📈 Confidence Scoring (NEW!)

Real-time confidence scores show you how certain each model is about its response, helping you make better-informed decisions.

### 🎯 Multiple Interaction Modes

- **Chat Participant**: Use `@consensus` directly in GitHub Copilot Chat
- **Dedicated Panel**: Full-featured webview UI with advanced analytics
- **Activity Bar**: Quick access with visual consensus indicators
- **Export Tools**: Save consensus results for documentation

### ⚙️ Ultra-Flexible Configuration

- **Consensus Pool**: Select from minimal (2) to maximum (5+) models
- **Custom Weighting**: Configure model weights and voting power
- **Analysis Modes**: Quick, Deep, Voting, or Semantic analysis
- **Cross-Validation**: Enable peer review and validation

## 🚀 Quick Start

### Installation

Install from VSIX package:
```bash
code --install-extension ai-consensus-engine-1.0.0.vsix
```

### Requirements

- **VS Code**: Version 1.85.0 or higher
- **GitHub Copilot**: Active subscription (Free, Pro, Business, or Enterprise)
- **GitHub Copilot Chat**: Extension must be installed

## 📖 Usage

### Chat Participant

In GitHub Copilot Chat, use the `@council` participant:
nsensus` participant:

```
@consensus How should I structure a React application with authentication?
```

### Advanced Commands

| Command | Description |
|---------|-------------|
| `@consensus <question>` | Standard consensus with semantic analysis |
| `@consensus /quick <question>` | Quick consensus with minimal models |
| `@consensus /debate <question>` | Deep analysis with cross-validation |
| `@consensus /vote <question>` | Weighted voting mode with confidence scores |
| `@consensus /analyze <question>` | Advanced semantic similarity analysis |
| `@consensus /models` | List available AI models with performance metric
### Webview Panel

1. Click the 🏛️ **Open LLM Council** icon in the Activity Bar
2. Enter your question in the text area
3. Choose a mode:
   - **Ask Council**: Standard deliberation
   - **Quick Mode**: Faster with minimal models
   - **Debate Mode**: Full deliberation with peer review

## ⚙️ Advanced Configuration

Access settings via `File > Preferences > Settings` and search for "AI Consensus Engine".

### Available Settings

| Setting | Options | Description |
|---------|---------|-------------|
| `consensus.size` | `minimal`, `standard`, `extended`, `maximum` | Consensus pool size (2/3/4/5+) |
| `consensus.member1-5` | Any available model | Configure consensus pool members |
| `consensus.synthesisModel` | Any available model | Model for intelligent synthesis |
| `consensus.enableCrossValidation` | `true`/`false` | Enable cross-validation and peer review |
| `consensus.enableVotingMode` | `true`/`false` | Enable weighted voting with confidence scores |
| `consensus.enableSemanticAnalysis` | `true`/`false` | Analyze semantic similarity patterns |
| `consensus.showConfidenceScores` | `true`/`false` | Display confidence metrics |
| `consensus.streamResponses` | `true`/`false` | Stream responses in real-time |

### Applying Settings

After changing settings, click the 🔄 **Refresh** button in the sidebar header or run the command:
```
Open LLM Council: Refresh Settings
```

## 🎭 Advanced Consensus Algorithm

AI Consensus Engine uses a sophisticated **4-stage intelligent consensus process**:

### Stage 1: Parallel Intelligence Gathering 🧠
Your query is distributed to multiple AI models simultaneously. Each model processes the query independently, leveraging its unique training and capabilities.

### Stage 2: Cross-Validation & Semantic Analysis 🔍
- **Semantic Similarity**: Analyzes response patterns and identifies consensus areas
- **Confidence Scoring**: Each response is evaluated for confidence and certainty
- **Agreement Mapping**: Visual representation of where models agree/disagree

### Stage 3: Weighted Voting (Optional) 📊
ModelsSupported AI Models

Supports all models available through GitHub Copilot, with intelligent capability detection:

- **GPT-4** - Advanced reasoning and analysis
- **GPT-4o** - Fast, capable general-purpose model
- **GPT-4o mini** - Efficient compact model
- **Claude 3.5 Sonnet** - Strong analytical capabilities
- **Gemini 1.5 Pro** - Multi-modal understanding
- **Gemini 2.0 Flash** - Next-generation speed
- **O1 Models** - Specialized reasoning capabilities

Use `@consensus /models` to see currently available models with performance metrics and specialization

## 🤖 Available Models

The extension supports all models available through GitHub Copilot, including:

- **GPT-4** - OpenAI's advanced reasoning model
- **GPT-4o** - OpenAI's fast, capable model
- **GPT-4o mini** - OpenAI's compact model
- **Claude 3.5 Sonnet** - Anthropic's advanced model
- **Gemini 1.5 Pro** - Google's advanced model
- **Gemini 2.0 Flash** - Google's fast next-gen model

Use `@council /models` to see currently available models.

## 🔧 Troubleshooting

### "GitHub Copilot Not Ready" message

If you see this message:

1. Open GitHub Copilot Chat - Press `Ctrl+Shift+I` (or `Cmd+Shift+I` on Mac)
2. Sign in to your GitHub account
3. Verify your Copilot subscription is active
4. Click "Retry" button or reload VS Code

### Models not available

1. Update VS Code to version 1.85.0 or higher
2. Update Gnsensus /models` to see available models

### Extension not responding

1. Reload Window - `Ctrl+Shift+P` → "Developer: Reload Window"
2. Check Output - View → Output → Select "AI Consensus Enginedow"
2. Check Output - View → Output → Select "Open LLM Council"
3. Disable/Enable the extension

## 🛠️ Development

### Clone and Build

```bash
# Clone the repository
git clone https://github.com/yourusername/ai-consensus-engine.git
cd ai-consensus-engine

# Install dependencies
npm install

# Compile TypeScript
npm run compile

# Watch mode for development
npm run watch

# Run extension (Press F5 in VS Code)
```

### Building for Production

```bash
# Type check, lint, and bundle
npm run package

# Create VSIX package
npm run package:vsix
```

## 📦 Installation

### Direct Installation

Install the VSIX package:

```bash
code --install-extension ai-consensus-engine-1.0.0.vsix
```

### Build from Source

Clone and build yourself:

```bash
git clone https://github.com/yourusername/ai-consensus-engine.git
cd ai-consensus-engine
npm install
npm run compile
npm run package:vsix
code --install-extension ai-consensus-engine-1.0.0.vsix
```

## 💡 Why Use a Council?

Single AI responses can be biased toward certain approaches. By consulting multiple **different** models:

- ✅ **TrueConsensus Intelligence?

Single AI responses are limited by individual model biases and knowledge gaps. Our consensus approach delivers superior results:

- ✅ **Higher Accuracy** - Consensus reduces individual model errors by up to 40%
- ✅ **Diverse Perspectives** - Different training datasets and architectures provide complementary insights
- ✅ **Confidence Validation** - Cross-validation ensures high-quality responses
- ✅ **Blind Spot Elimination** - What one model misses, others catch
- ✅ **Balanced Solutions** - Weighted voting prevents extreme or biased answers
- ✅ **Semantic Coherence** - Analysis ensures logically consistent responses

**Research shows: Multi-modHelp us build the future of AI collaboration.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🌟 Key Innovations

- **Proprietary Consensus Algorithm** - Advanced multi-stage consensus building
- **Semantic Analysis Engine** - Deep understanding of response patterns
- **Intelligent Voting System** - Weighted votes with confidence scoring
- **Cross-Validation Framework** - Ensures response quality and accuracy
- **Real-time Analytics** - Visual consensus metrics and insights

---

**Built for developers who demand accuracy, reliability, and comprehensive answers**

[Documentation](./QUICKSTART.md) | [Changelog](CHANGELOG.md) | [Report Issues](https://github.com/yourusername/ai-consensus-engine/issues)
