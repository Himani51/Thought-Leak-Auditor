# Thought Leak Auditor

Trust your AI, but verify its reasoning. Thought Leak Auditor is an enterprise-grade AI auditing tool that analyzes AI-generated answers to detect logical gaps, missing assumptions, and hallucination risks before they impact your business.

## Features

- **Dual-Critic Engine**: Evaluates outputs through both conservative (strict) and lenient (standard) lenses to get a balanced hallucination risk score.
- **Logical Gap Detection**: Automatically identifies missing steps, weak assumptions, and internal contradictions in the AI's reasoning chain.
- **Auto-Correction**: Provides a logically sound, corrected rewrite of the original response.
- **Interactive UI**: Built with React, Tailwind CSS, and Framer Motion for a polished, fluid user experience.

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/thought-leak-auditor.git
   cd thought-leak-auditor
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Copy the `.env.example` file to `.env` and add your Gemini API key.
   ```bash
   cp .env.example .env
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

## Tech Stack

- **Frontend**: React 19, Vite
- **Styling**: Tailwind CSS 4, shadcn/ui
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **AI Engine**: Google Gemini API (`gemini-3`)

## License

MIT
