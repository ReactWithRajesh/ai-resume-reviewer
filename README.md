# AI Resume Reviewer

> An AI-powered platform that helps job seekers analyze, optimize, and tailor resumes for Applicant Tracking Systems (ATS) and specific job opportunities.

AI Resume Reviewer turns resume feedback into a clear, actionable workflow: upload a resume, extract important information, compare it with a job description, identify gaps, and generate stronger, more relevant content.

## Why This Project?

Job seekers often lose opportunities because of:

- Resumes that fail ATS readability checks
- Missing keywords from target job descriptions
- Weak, repetitive, or vague achievements
- Lack of measurable results
- Generic applications across multiple roles
- Limited access to affordable resume feedback

A strong resume can be overlooked simply because it is difficult to parse or does not clearly match the role.

## What It Solves

The platform provides a structured AI-assisted review process:

1. Upload a resume.
2. Validate and extract its content.
3. Parse experience, skills, education, projects, and certifications.
4. Calculate an estimated ATS compatibility score.
5. Compare the resume with a job description.
6. Highlight strengths, weaknesses, and missing keywords.
7. Rewrite selected content with a professional tone.
8. Generate cover letter and LinkedIn profile suggestions.

## Core Features

### Resume Upload and Parsing

- Supports PDF and DOCX files
- Validates file type and size
- Extracts resume sections and structured candidate data
- Identifies contact information, experience, education, skills, and projects

### ATS Score

- Estimated ATS compatibility score
- Format and readability evaluation
- Resume completeness check
- Keyword alignment analysis
- Action verb and achievement quality
- Clear explanations and prioritized recommendations

### Resume Analysis

- Overall resume summary
- Strengths and improvement areas
- Grammar and repetition checks
- Missing or weakly represented skills
- Section-by-section feedback
- Role-specific keyword suggestions

### Resume Rewrite

- Improves clarity and professional tone
- Strengthens action verbs and results
- Adds concise, impact-focused language
- Preserves the user's original facts
- Prevents unsupported experience or fabricated metrics

### Job Matching

- Matches resume content with a target job description
- Calculates an overall match percentage
- Lists matching and missing skills
- Highlights qualification gaps
- Suggests relevant resume improvements
- Identifies important role-specific keywords

### Cover Letter Generator

- Creates personalized letters from the resume and job description
- Supports multiple tones and lengths
- Includes relevant achievements and role requirements
- Provides editable, user-controlled results

### LinkedIn Profile Review

- Improves headline and About sections
- Reviews experience descriptions and skills
- Checks role and keyword alignment
- Highlights inconsistencies with the resume
- Suggests a stronger professional positioning

## MVP Scope

The minimum viable product includes:

- User authentication
- Resume upload and parsing
- ATS compatibility analysis
- Resume overview and recommendations
- Job description matching
- AI-powered content rewriting
- Cover letter generation
- Analysis history
- Razorpay-based premium plans
- Copy or download generated content

## How It Works

```text
Resume or Job Description
          |
          v
Upload and Validation
          |
          v
Text Extraction and Parsing
          |
          v
ATS and Keyword Analysis
          |
          v
AI Recommendations and Rewriting
          |
          v
Job Match, Cover Letter, and LinkedIn Review
```

## ATS Score Breakdown

| Category | Points | Evaluation |
|---|---:|---|
| Format and readability | 20 | Structure, spacing, headings, and parsing compatibility |
| Resume completeness | 15 | Contact details, summary, experience, education, and skills |
| Keyword alignment | 25 | Match with the selected job description |
| Experience quality | 20 | Action verbs, responsibilities, and measurable outcomes |
| Grammar and clarity | 10 | Language, repetition, and readability |
| ATS compatibility | 10 | Standard sections and avoidable formatting risks |

> The ATS score is an estimated compatibility indicator. It does not guarantee shortlisting or hiring, as every employer and ATS uses different rules.

## Future Roadmap

- Multiple resume versions
- Resume templates for different industries
- LinkedIn profile import
- Interview questions based on resume and job description
- AI interview practice
- Job board integrations
- GitHub and portfolio analysis
- Multi-language resume support
- Career dashboard and skill-gap tracking
- Team and university accounts

## Technology Stack

- **Framework:** Next.js with the App Router
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **UI Library:** shadcn/ui
- **Forms:** React Hook Form
- **Validation:** Zod
- **State Management:** Zustand
- **Database:** Supabase PostgreSQL
- **Authentication:** Auth.js
- **Storage:** Supabase Storage
- **AI:** Google Gemini and Groq API
- **Payments:** Razorpay
- **Deployment:** Vercel

## Project Setup

### Prerequisites

- Node.js 20 or later
- npm or pnpm
- A Supabase project
- Gemini and Groq API keys
- Razorpay test credentials

### 1. Clone the Repository

```bash
git clone https://github.com/ReactWithRajesh/ai-resume-reviewer.git
cd ai-resume-reviewer
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
AUTH_SECRET=
GEMINI_API_KEY=
GROQ_API_KEY=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Never commit real API keys or secrets to the repository.

### 4. Start the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### 5. Available Commands

```bash
npm run dev     # Start the local development server
npm run build   # Create a production build
npm run start   # Run the production build
npm run lint    # Check code quality
```

## Privacy and Responsible AI

- Resume data should be encrypted in transit and at rest.
- AI providers must not receive data beyond the required processing scope.
- Generated content must be clearly marked for user review.
- The AI must not invent employment history, degrees, or metrics.
- Users should be able to delete uploads and analysis history.
- The platform should avoid hiring guarantees and protected-characteristic assumptions.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request with a clear description.

Please open an issue first for large architectural or feature changes.

## License

Licensed under the [MIT License](LICENSE).
