# AI Master's Hub

**AI Master's Hub** is a bilingual (English / Spanish) web application showcasing the profiles, skills, and resumes of graduates from the **2024–2025 Master's in Artificial Intelligence at EDEM Business School**. Built so recruiters and hiring teams can filter classmates by technical interests, explore profiles, download CVs, and generate tailored Gemini-powered introductions.

**Live Site:** [ai-masters-hub.vercel.app](https://ai-masters-hub.vercel.app)

<img width="1354" height="815" alt="web-screenshot" src="https://github.com/user-attachments/assets/86e55da7-5588-478f-b198-3bba099df257" />

---

## Features

- **Bilingual EN / ES Experience:** Instant switching across classmate bios, skills, and downloadable resumes.
- **Interest Filtering & Search:** Filter graduate profiles by specialization (Gen AI, Machine Learning, Data Science, Frontend, UX/UI).
- **AI Introduction Generator:** Built with Genkit and Gemini to draft personalized candidate outreach summaries.
- **Modern UI:** Built with Next.js 15, TypeScript, Tailwind CSS, and Radix UI components.

---

## Prerequisites

- Node.js
- npm or yarn

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/cokecancook/ai-masters-hub.git
   cd ai-masters-hub
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

---

## Development

To start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:9002`.

---

## Building for Production

```bash
npm run build
npm run start
```

---

## Project Structure

```
├── src/              # Source files
│   ├── app/          # Next.js app directory
│   ├── ai/           # Genkit / Gemini flows
│   ├── components/   # React components
├── public/           # Static assets, student JSON data & resumes
├── docs/             # Project blueprint
```

---

## Available Scripts

- `npm run dev` — Start development server
- `npm run build` — Build for production
- `npm run start` — Start production server
- `npm run lint` — Run ESLint
- `npm run typecheck` — Run TypeScript type checking

---

## License

This project is licensed under the MIT License — see the LICENSE file for details.
