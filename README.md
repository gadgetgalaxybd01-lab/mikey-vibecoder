# 🚀 Mikey the Coder

**Mikey the Coder** is the ultimate AI-powered website cloner and editor. Inspired by "Open Lovable" and optimized for speed and flexibility, it allows you to clone any website and edit it in real-time using natural language commands.

<img src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExbmZtaHFleGRsMTNlaWNydGdianI4NGQ4dHhyZjB0d2VkcjRyeXBucCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/ZFVLWMa6dVskQX0qu1/giphy.gif" alt="Mikey the Coder Demo" width="100%"/>

## ✨ Features

- 🌐 **Clone Any Site**: Paste a URL and let Firecrawl scrape and rebuild it.
- 🤖 **AI Chat Editor**: Edit the cloned site by chatting with AI (e.g., "make the header black").
- 💻 **Modern Tech Stack**: Generates Next.js, React, and Tailwind CSS code.
- 🔌 **Plug & Play API Keys**: Easily add your own keys for Firecrawl, OpenAI, Gemini, Anthropic, and Groq.
- 🏠 **Local LLM Support**: Run models locally via Ollama (Qwen, DeepSeek, etc.) for uncensored or private coding sessions.
- ⚡ **Vite Sandbox**: Fast preview and iteration.

## 🚀 Getting Started

### 1. Prerequisites

- Node.js (v18 or higher)
- pnpm or npm

### 2. Installation

Clone the repository and install dependencies:

```bash
# Clone your repository
# git clone https://github.com/yourusername/mikey-the-coder.git
# cd mikey-the-coder

# Install dependencies
pnpm install # or npm install
```

### 3. Environment Setup

Create a `.env` file in the root directory (you can copy `.env.example`) and fill in your API keys:

```env
# Firecrawl API Key (Required for scraping)
FIRECRAWL_API_KEY=your_firecrawl_api_key_here

# LLM API Keys (Fill at least one)
OPENAI_API_KEY=your_openai_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
```

### 4. Run Development Server

```bash
pnpm dev # or npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## 🛠️ Tech Stack

- **Framework**: Next.js 15
- **Styling**: Tailwind CSS
- **Scraping**: Firecrawl API
- **AI SDK**: Vercel AI SDK
- **Icons**: Lucide React

## 📄 License

MIT