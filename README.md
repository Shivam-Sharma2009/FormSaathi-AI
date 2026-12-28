<div align="center">

# FormSaathi AI 🇮🇳

### Big paperwork. Clear next steps.

Understand public-service notices in simple language.

[**Open Live App →**](https://formsaathi-ai-user.vercel.app/)

[![CI](https://img.shields.io/github/actions/workflow/status/Shivam-Sharma2009/FormSaathi-AI/ci.yml?branch=main&label=CI)](https://github.com/Shivam-Sharma2009/FormSaathi-AI/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Languages](https://img.shields.io/badge/Languages-English%20%7C%20Hindi-blue.svg)](#features)

</div>

---

## About

Government notices, scholarship updates and admission circulars can be difficult to understand. **FormSaathi AI** turns a notice into a clear summary, important details and a practical checklist.

Paste the notice text or upload an image. Choose English or Hindi, then review the extracted information and its supporting text.

> FormSaathi AI is an independent project, not an official government service. Always verify important details with the original notice.

## Live links

| Service | Link |
|---|---|
| Frontend | [formsaathi-ai-user.vercel.app](https://formsaathi-ai-user.vercel.app/) |
| Backend API | [form-saathi-ai-blue.vercel.app](https://form-saathi-ai-blue.vercel.app/) |
| API health | [Check status](https://form-saathi-ai-blue.vercel.app/api/health) |
| Source code | [GitHub repository](https://github.com/Shivam-Sharma2009/FormSaathi-AI) |

## Features

- **Notice summaries** in simple English or Hindi.
- **Image OCR** for JPG, PNG and WEBP files using Tesseract.js.
- **Important details** such as dates, documents and eligibility clues.
- **Evidence excerpts** to help check results against the original notice.
- **Action checklist** with suggested next steps.
- **Demo Mode** with rule-based extraction when AI is not configured or unavailable.
- **Responsive design** with light and dark themes.
- **Loading skeleton**, smooth result scrolling and an IST flip clock.
- **Backend safeguards** including upload limits, rate limiting, security headers and CORS checks.

## How it works

1. Paste notice text or upload a supported image.
2. The backend extracts text from an image using OCR.
3. The notice is analyzed using the configured AI provider, or the rule-based Demo Mode.
4. FormSaathi displays a summary, key details, dates and next steps.
5. Check the evidence and confirm important information with the official notice.

## Technology

| Part | Tools |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express |
| OCR | Tesseract.js |
| Upload handling | Multer |
| AI integration | Gemini API format and OpenAI-compatible API format |
| Security | Helmet, CORS, express-rate-limit |
| Hosting | Vercel |
| Tests | Node.js test runner, GitHub Actions |

The repository also includes a Firebase Cloud Functions v2 adapter.

## Run locally

**Requirements:** Node.js 20+, npm and Git.

### 1. Clone

\`\`\`bash
git clone https://github.com/Shivam-Sharma2009/FormSaathi-AI.git
cd FormSaathi-AI
\`\`\`

### 2. Install backend dependencies

\`\`\`bash
cd admin
npm install
\`\`\`

### 3. Configure environment

Create \`admin/.env\`:

\`\`\`env
PORT=3001
CLIENT_ORIGIN=http://localhost:5173
OCR_LANGS=eng+hin

# Optional: leave blank to use Demo Mode
AI_BASE_URL=
AI_MODEL=
AI_API_KEY=
\`\`\`

Keep real API keys on the backend. Never commit \`.env\` or put credentials in frontend code.

### 4. Start the backend

From \`admin/\`:

\`\`\`bash
npm run dev
\`\`\`

Backend health: [http://localhost:3001/api/health](http://localhost:3001/api/health)

### 5. Start the frontend

Open another terminal from the repository root:

\`\`\`bash
cd user
npx serve . -l 5173
\`\`\`

Open [http://localhost:5173](http://localhost:5173).

For local testing, set the \`formsaathi-api-base\` meta tag in \`user/index.html\` to \`http://localhost:3001\`. Restore the deployed backend URL before publishing.

## API

### \`GET /api/health\`

Checks whether the backend is responding and reports whether all AI configuration values are present.

### \`POST /api/analyze\`

Accepts \`multipart/form-data\`:

| Field | Description |
|---|---|
| \`text\` | Notice text, up to 30,000 characters |
| \`language\` | \`en\` or \`hi\` |
| \`image\` | Optional JPG, PNG or WEBP image, up to 5 MB |

The response includes \`mode\` (\`ai\` or \`demo\`), summary, key points, dates, document mentions, eligibility clues, checklist and caveats.

## Tests

Run the backend checks:

\`\`\`bash
cd admin
npm test
\`\`\`

GitHub Actions also checks frontend and backend syntax and runs the API tests on pushes and pull requests to \`main\`.

[View CI results](https://github.com/Shivam-Sharma2009/FormSaathi-AI/actions)

## Notes

- Demo Mode is rule-based, not AI-generated. It recognizes selected notice patterns but can miss context.
- OCR may make mistakes with blurred, skewed or handwritten documents.
- AI output can be incomplete or incorrect. Evidence excerpts help with checking but do not guarantee accuracy.
- When AI is enabled, notice text is sent to the configured provider. Review that provider's privacy terms before submitting sensitive information.
- Always confirm deadlines, eligibility, fees and required documents with the original official source.

## Contributing

Bug reports and contributions are welcome. Fork the repository, create a feature branch, test your changes and open a pull request.

## License

This project is released under the [MIT License](LICENSE).

---

<div align="center">

**Made with ❤️ by [Shivam Sharma](https://github.com/Shivam-Sharma2009)**

[Live App](https://formsaathi-ai-user.vercel.app/) · [GitHub](https://github.com/Shivam-Sharma2009/FormSaathi-AI)

</div>
