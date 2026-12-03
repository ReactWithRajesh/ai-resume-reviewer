# AI Resume Reviewer — Project Roadmap

This document explains how to build AI Resume Reviewer step by step.

## Phase 1: Project Setup

- [ ] Initialize the Next.js project with the App Router.
- [ ] Configure TypeScript and Tailwind CSS.
- [ ] Install shadcn/ui.
- [ ] Configure Zustand for application state.
- [ ] Configure React Hook Form and Zod.
- [ ] Create the primary folders:
  - `app/`
  - `components/`
  - `lib/`
  - `store/`
  - `types/`
  - `supabase/`
- [ ] Configure ESLint and environment variables.

## Phase 2: Database Setup

- [ ] Create a Supabase project.
- [ ] Create the authentication configuration.
- [ ] Create database tables:
  - `users`
  - `resumes`
  - `resume_sections`
  - `analyses`
  - `job_descriptions`
  - `job_matches`
  - `cover_letters`
  - `payments`
- [ ] Enable row-level security.
- [ ] Create storage buckets for resume uploads.
- [ ] Add database policies so users can access only their own data.

### Suggested Core Tables

- `profiles`: User profile information
- `resumes`: Original uploaded files and extracted text
- `resume_analyses`: ATS scores and AI recommendations
- `job_descriptions`: Saved target job descriptions
- `job_matches`: Resume-to-job comparison results
- `cover_letters`: Generated cover letters
- `subscriptions`: Payment and plan information

## Phase 3: Authentication

- [ ] Configure Auth.js.
- [ ] Add email/password authentication.
- [ ] Add Google OAuth.
- [ ] Create protected routes.
- [ ] Connect authenticated users to Supabase profiles.
- [ ] Add sign-in, sign-up, forgot-password, and sign-out flows.
- [ ] Create a user dashboard.

## Phase 4: Design System

- [ ] Create reusable shadcn/ui components.
- [ ] Design the landing page.
- [ ] Create navigation and the dashboard layout.
- [ ] Add responsive styles for mobile and desktop.
- [ ] Create loading, empty, success, and error states.
- [ ] Define consistent colors, typography, and spacing.
- [ ] Verify keyboard navigation and accessibility.

## Phase 5: Resume Upload

- [ ] Create a resume upload component.
- [ ] Accept PDF, DOCX, and TXT files.
- [ ] Validate file type and file size.
- [ ] Upload the file to Supabase Storage.
- [ ] Store the upload record in the database.
- [ ] Display upload progress and errors.
- [ ] Add an option to replace or delete a resume.

## Phase 6: Resume Parsing

- [ ] Extract text from PDF files.
- [ ] Extract text from DOCX files.
- [ ] Process plain-text resumes.
- [ ] Convert extracted text into structured sections:
  - Contact information
  - Professional summary
  - Work experience
  - Education
  - Skills
  - Projects
  - Certifications
- [ ] Store normalized section data.
- [ ] Allow users to edit parsed information.
- [ ] Detect parsing errors and low-quality extraction.

## Phase 7: ATS Analysis

- [ ] Calculate format and readability points.
- [ ] Check resume completeness.
- [ ] Check section headings and document structure.
- [ ] Analyze action verbs and result-focused language.
- [ ] Identify weak or repetitive wording.
- [ ] Detect grammar and clarity issues.
- [ ] Generate category-level ATS scores.
- [ ] Produce prioritized improvement recommendations.
- [ ] Store analysis results for later review.

## Phase 8: Job Description Matching

- [ ] Create a job description input form.
- [ ] Extract required skills and qualifications.
- [ ] Normalize tools, technologies, and role terminology.
- [ ] Compare the resume with the target job description.
- [ ] Generate a match percentage.
- [ ] Display matching and missing keywords.
- [ ] Separate required and preferred skills.
- [ ] Recommend relevant, factual resume changes.
- [ ] Save match history.

## Phase 9: AI Resume Rewrite

- [ ] Select an AI provider based on the task.
- [ ] Use Gemini for detailed analysis and rewriting.
- [ ] Use Groq for fast or high-volume responses.
- [ ] Create strict prompts that prevent fabricated facts.
- [ ] Rewrite the selected summary or experience section.
- [ ] Allow users to compare before-and-after text.
- [ ] Let users approve or reject suggestions.
- [ ] Preserve original dates, employers, degrees, and metrics.
- [ ] Track AI usage for subscription limits.

## Phase 10: Cover Letter Generator

- [ ] Combine resume data with the target job description.
- [ ] Add company name and target role inputs.
- [ ] Generate a structured cover letter.
- [ ] Add tone and length options.
- [ ] Allow editing before export.
- [ ] Save multiple cover-letter versions.
- [ ] Export or copy generated content.

## Phase 11: LinkedIn Profile Review

- [ ] Add LinkedIn headline and profile text inputs.
- [ ] Analyze headline and About sections.
- [ ] Review experience descriptions and skills.
- [ ] Compare LinkedIn content with the resume.
- [ ] Identify keyword gaps and inconsistencies.
- [ ] Generate improved profile sections.
- [ ] Clearly label generated suggestions for review.

## Phase 12: Payments

- [ ] Configure Razorpay test credentials.
- [ ] Create subscription plans.
- [ ] Create a checkout flow.
- [ ] Verify Razorpay payments securely.
- [ ] Configure webhook handling.
- [ ] Update subscription status in Supabase.
- [ ] Add usage limits for free and paid plans.
- [ ] Create billing and plan-management pages.

## Phase 13: User Dashboard

- [ ] Display uploaded resumes.
- [ ] Display recent ATS analyses.
- [ ] Display saved job matches.
- [ ] Display generated cover letters.
- [ ] Show remaining AI usage.
- [ ] Add delete and retry actions.
- [ ] Create a central review workspace.

## Phase 14: Security and Privacy

- [ ] Keep API keys on the server only.
- [ ] Validate every API request.
- [ ] Secure server actions and route handlers.
- [ ] Enable row-level security.
- [ ] Add file upload limits.
- [ ] Delete or expire unused uploads.
- [ ] Add account deletion.
- [ ] Avoid sending personal data to AI providers unnecessarily.
- [ ] Document data processing and retention behavior.

## Phase 15: Testing

- [ ] Test authentication flows.
- [ ] Test PDF and DOCX uploads.
- [ ] Test invalid and oversized files.
- [ ] Test resume parsing edge cases.
- [ ] Test ATS score calculations.
- [ ] Test AI fallback behavior.
- [ ] Test payment success and failure cases.
- [ ] Test mobile layouts.
- [ ] Test accessibility.
- [ ] Test database permissions.

## Phase 16: Deployment

- [ ] Confirm a successful local production build.
- [ ] Push the final code to GitHub.
- [ ] Create or verify the Vercel project.
- [ ] Add production environment variables.
- [ ] Configure Supabase production settings.
- [ ] Configure Razorpay production credentials and webhooks.
- [ ] Configure the custom domain.
- [ ] Test the production deployment.
- [ ] Monitor logs and errors.

## Phase 17: Post-MVP Features

- [ ] Multiple resume versions
- [ ] Resume templates
- [ ] Interview question generation
- [ ] AI mock interview practice
- [ ] LinkedIn profile import
- [ ] Job board integrations
- [ ] GitHub and portfolio review
- [ ] Salary and skill-demand insights
- [ ] Multi-language support
- [ ] Team and university accounts

## Environment Variables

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
NEXT_PUBLIC_APP_URL=
```

Never commit real secrets or expose service-role and payment secrets in browser-side code.

## Suggested MVP Build Order

1. Authentication
2. Database and storage
3. Resume upload
4. Resume parsing
5. ATS analysis
6. Job description matching
7. Resume rewriting
8. Cover letter generation
9. Razorpay subscriptions
10. LinkedIn profile review
11. Testing and deployment

## Definition of an MVP

The MVP is complete when a user can:

- Create an account.
- Upload a resume.
- Receive a structured resume analysis.
- View an ATS compatibility score.
- Compare the resume with a job description.
- Receive prioritized improvement suggestions.
- Rewrite selected resume content.
- Generate a tailored cover letter.
- Upgrade through Razorpay.
- Manage and download saved work.
