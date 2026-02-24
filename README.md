# Vibestart

<div align="center">

![AI Test Case Generator](https://img.shields.io/badge/AI-Powered-purple)
![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-active-success)

**Modern AI-Powered Test Case Generation**

A sleek, one-page web interface for generating comprehensive test cases using artificial intelligence.

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Usage](#-usage) • [Contributing](#-contributing)

</div>

---

## 🌟 Overview

Vibestart is a modern web application that leverages AI to automatically generate test cases from requirements, user stories, or code snippets. Built with cutting-edge web technologies, it provides an intuitive interface for developers and QA engineers to streamline their testing workflow.

## ✨ Features

- **🤖 AI-Powered Generation** - Automatically generate comprehensive test cases from simple descriptions
- **⚡ Real-time Preview** - See generated test cases instantly as you type
- **📋 Multiple Export Formats** - Export to JSON, CSV, or copy directly to clipboard
- **🎨 Modern UI** - Beautiful, responsive design with dark mode support
- **🔧 Customizable Templates** - Define custom test case templates for your projects
- **📊 Test Coverage Analysis** - Visual breakdown of test coverage by scenario
- **🔑 History & Favorites** - Save and organize your generated test cases
- **🌐 RESTful API** - Integrate test generation into your existing CI/CD pipeline

## 🎯 Use Cases

- Generate test cases from user stories and requirements
- Create boundary test cases from API specifications
- Generate acceptance criteria for feature development
- Produce regression test suites from code changes
- Build end-to-end test scenarios from wireframes

## 🚀 Tech Stack

- **Frontend Framework** - React 18+ / Next.js 14+
- **UI Components** - shadcn/ui / Radix UI
- **Styling** - Tailwind CSS
- **State Management** - Zustand / Redux Toolkit
- **AI Integration** - OpenAI GPT-4 / Anthropic Claude API
- **Type Safety** - TypeScript
- **Build Tool** - Vite / Turbopack
- **Testing** - Vitest / Playwright

## 📦 Installation

### Prerequisites

- Node.js 18+ and npm/yarn/pnpm
- An API key from OpenAI or Anthropic

### Clone & Install

```bash
# Clone the repository
git clone https://github.com/yourusername/vibestart.git
cd vibestart

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Add your API key to .env
# echo "VITE_OPENAI_API_KEY=your_key_here" >> .env
```

## 🏃 Usage

### Development Server

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Production Build

```bash
npm run build
npm run preview
```

### CLI Usage (Optional)

```bash
# Generate test cases from a file
npx vibestart generate --input requirements.txt --output test-cases.json

# Generate from stdin
echo "User login with email and password" | npx vibestart generate
```

## 🎨 Screenshots

<div align="center">

### Main Interface
*Coming soon*

### Dark Mode
*Coming soon*

### Export Options
*Coming soon*

</div>

## 📖 API Reference

### POST /api/generate

Generate test cases from a description.

```json
{
  "description": "User login with email and password",
  "options": {
    "format": "gherkin",
    "includeNegative": true,
    "coverageLevel": "high"
  }
}
```

### Response

```json
{
  "testCases": [
    {
      "id": "tc-001",
      "title": "Successful login with valid credentials",
      "steps": ["Navigate to login page", "Enter email", "Enter password", "Click submit"],
      "expectedResult": "User is redirected to dashboard"
    }
  ],
  "metadata": {
    "coverage": "85%",
    "generatedAt": "2024-02-24T10:00:00Z"
  }
}
```

## 🔧 Configuration

Create a `.env` file in the root directory:

```env
# AI Provider (openai or anthropic)
VITE_AI_PROVIDER=openai

# API Keys
VITE_OPENAI_API_KEY=sk-...
VITE_ANTHROPIC_API_KEY=sk-ant-...

# Model Selection
VITE_MODEL=gpt-4-turbo-preview

# Application Settings
VITE_MAX_TEST_CASES=50
VITE_DEFAULT_LANGUAGE=en
```

## 🧪 Testing

```bash
# Run unit tests
npm test

# Run E2E tests
npm run test:e2e

# Coverage report
npm run test:coverage
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [shadcn/ui](https://ui.shadcn.com/)
- AI powered by [OpenAI](https://openai.com/) and [Anthropic](https://www.anthropic.com/)
- Icons by [Lucide](https://lucide.dev/)

## 📞 Support

- 📧 Email: support@vibestart.dev
- 💬 Discord: [Join our community](https://discord.gg/vibestart)
- 🐦 Twitter: [@vibestart_dev](https://twitter.com/vibestart_dev)
- 📖 Documentation: [docs.vibestart.dev](https://docs.vibestart.dev)

---

<div align="center">
Made with ❤️ by the Vibestart team
</div>
