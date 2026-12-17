🚀 The Boring Education — TBE Platform

<p align="center">
  <strong>A unified learning ecosystem built for developers, students, and future engineers.</strong>
</p><p align="center">
  <img src="https://img.shields.io/badge/Monorepo-Turborepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white" />
  <img src="https://img.shields.io/badge/Framework-Next.js-black?style=for-the-badge&logo=next.js" />
  <img src="https://img.shields.io/badge/Language-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Package_Manager-pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white" />
</p><p align="center">
  <img src="https://img.shields.io/badge/Architecture-Modular-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Testing-Vitest-6E9F18?style=flat-square&logo=vitest" />
  <img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Deployment-Vercel-black?style=flat-square&logo=vercel" />
</p>---

📌 Overview

TBE Platform is a comprehensive Turborepo monorepo powering the digital ecosystem of The Boring Education.

It brings together multiple learning applications, developer tools, shared packages, and centralized infrastructure into a unified workspace designed for scalability, maintainability, and rapid development.

From interview preparation and technical learning to DSA practice, quizzes, and resume building, TBE aims to provide an integrated learning experience across the developer journey.

🎯 Core Objectives

- Build a unified ecosystem of learning applications.
- Maintain reusable UI components and shared business logic.
- Reduce duplication through centralized packages.
- Enable consistent development workflows across applications.
- Improve reliability through automated testing and CI/CD.
- Support independent application deployment within a shared codebase.

---

🏗️ System Architecture

tbe-platform/
│
├── apps/                           # Applications & Services
│   ├── platform/                   # Main Learning Platform
│   ├── prep-yatra/                 # Interview Preparation
│   ├── quizes/                     # Interactive Quiz Platform
│   ├── onboarding/                 # User Onboarding & Registration
│   ├── api/                        # Centralized API Service
│   ├── techyatra/                  # Technology Learning Roadmaps
│   ├── dsayatra/                   # DSA Practice Platform
│   ├── resume-yatra/               # Resume Builder
│   └── testing/                    # Testing & Quality Tooling
│
├── packages/                       # Shared Workspace Packages
│   ├── components/                 # Reusable UI Components
│   ├── hooks/                      # Shared React Hooks
│   ├── utils/                      # Utility Functions
│   ├── types/                      # TypeScript Definitions
│   ├── constants/                  # Shared Constants
│   ├── services/                   # API & Service Layer
│   ├── auth/                       # Authentication Logic
│   ├── interface/                  # Interface Definitions
│   ├── config/                     # Shared Configuration
│   ├── eslint-config/               # ESLint Presets
│   └── typescript-config/           # TypeScript Presets
│
├── docs/                            # Engineering Documentation
│
├── .github/
│   └── workflows/                  # CI/CD Automation
│
├── turbo.json                       # Turborepo Pipeline Configuration
├── pnpm-workspace.yaml              # Workspace Configuration
├── package.json                     # Root Scripts & Dependencies
└── README.md                        # Project Documentation

🧩 Architecture Principles

Principle| Implementation
Modularity| Independent apps within a shared workspace
Reusability| Centralized UI, hooks, utilities, and services
Type Safety| Shared TypeScript definitions and configs
Scalability| Turborepo task orchestration and caching
Maintainability| Consistent conventions and centralized tooling
Quality| Automated linting, type checks, and testing

---

📱 Applications

Application| Port| Technology| Purpose
Platform| 3000| Next.js| Main learning ecosystem
Prep Yatra| 3001| Next.js| Interview preparation
Quizes| 3002| Next.js| Interactive quizzes and analytics
Onboarding| 3003| Vite + React| User registration and onboarding
API| 3004| Next.js| Centralized API service
Tech Yatra| —| Next.js| Technology learning roadmaps
DSA Yatra| —| Next.js| Data structures and algorithms
Resume Yatra| —| Next.js| Resume creation and management

---

🛠️ Tech Stack

Category| Technology
Monorepo| Turborepo
Package Manager| pnpm
Frontend| Next.js, React, Vite
Language| TypeScript
Backend| Next.js API
Database| MongoDB
Authentication| NextAuth / Shared Auth
Testing| Vitest, MSW
Code Quality| ESLint, TypeScript
SEO| Lighthouse, next-sitemap, JSON-LD
API Deployment| Google Cloud Run
Frontend Deployment| Vercel
CI/CD| GitHub Actions

---

⚡ Getting Started

Prerequisites

Ensure the following tools are installed:

- Node.js: ">= 20.x"
- pnpm: ">= 9.12.0"
- MongoDB: Local instance or cloud database

Install pnpm if needed:

npm install -g pnpm@9.15.9

1. Clone the Repository

git clone <repository-url>

cd tbe-platform

2. Install Dependencies

pnpm install

3. Configure Environment Variables

Create your local environment configuration:

cp .env.example .env.local

Configure the required credentials and service URLs in ".env.local".

4. Start Development

Run all configured applications:

pnpm dev

Or start individual applications:

pnpm dev:platform
pnpm dev:prep-yatra
pnpm dev:quizes
pnpm dev:onboarding
pnpm dev:api
pnpm dev:techyatra
pnpm dev:dsayatra
pnpm dev:resume-yatra

---

📦 Shared Packages

The shared packages layer provides common functionality across the entire ecosystem.

Package| Description
"@tbe/components"| Reusable UI components, forms, modals, buttons, and layouts
"@tbe/hooks"| Shared React hooks for authentication, APIs, analytics, and application logic
"@tbe/utils"| Utility functions, database helpers, and API utilities
"@tbe/types"| Shared TypeScript interfaces and definitions
"@tbe/constants"| Common constants and application configurations
"@tbe/services"| API service functions and integrations
"@tbe/auth"| Authentication logic and reusable authentication components

Example Usage

import { Button, Card, Modal } from "@tbe/components";

import { useAuth, useApi } from "@tbe/hooks";

import { connectToDatabase, sendRequest } from "@tbe/utils";

import { User, APIResponse } from "@tbe/types";

---

🧑‍💻 Development Workflow

Build

# Build the entire workspace
pnpm build

# Build individual applications
pnpm build:platform
pnpm build:prep-yatra
pnpm build:quizes
pnpm build:onboarding
pnpm build:api

Code Quality

# Lint workspace
pnpm lint

# Format code
pnpm format

# TypeScript validation
pnpm check-types

Package Management

# Install workspace dependencies
pnpm install

# Add a dependency to a specific application
pnpm --filter @tbe/platform add <package>

# Add a dependency to the workspace root
pnpm add -w <package>

---

🧪 Testing & Quality Assurance

The testing infrastructure lives in "apps/testing/" and uses Vitest and Mock Service Worker (MSW).

Available Commands

# Run all tests
pnpm test

# Unit tests
pnpm test:unit

# Watch mode
pnpm test:unit:watch

# API endpoint tests
pnpm test:api

# Generate coverage report
pnpm test:coverage

Coverage Requirements

Metric| Minimum
Statements| 70%
Branches| 65%

CI Validation

Automated checks run on pull requests targeting the "development" and "production" branches.

- Build validation
- Lint checks
- TypeScript validation
- Automated tests

For detailed testing documentation, see ""apps/testing/README.md"" (apps/testing/README.md).

For ongoing refactoring and stability work, see ""docs/code-stability.md"" (docs/code-stability.md).

---

🔍 SEO & Search Optimization

TBE includes automated SEO tooling to improve search visibility and technical SEO health across applications.

SEO Audit

# Audit local applications
pnpm seo:audit

# Audit production URLs
pnpm seo:audit:prod

Sitemap Generation

Sitemaps and "robots.txt" files are generated during the build process using "next-sitemap".

pnpm build:platform

Expected output:

public/
├── sitemap.xml
└── robots.txt

SEO Inspector

A visual dashboard for monitoring SEO performance is available through the testing application.

cd apps/testing

pnpm dev

Open:

http://localhost:3099/seo

Features include:

- Lighthouse score monitoring
- Meta tag validation
- Route indexing status
- SEO priority inspection
- SEO improvement tracking

Structured Data

Reusable SEO components support JSON-LD structured data for enhanced search results.

Example:

import { SEO } from "@tbe/components";

<SEO
  seoMeta={seoMeta}
  schema={{
    type: "Course",
    course: {
      name: "JavaScript Basics",
      description: "Learn JavaScript from scratch",
      skillLevel: "Beginner",
    },
  }}
/>

Supported schema examples include:

- Course
- FAQPage

SEO Automation

Lighthouse audits are configured to run:

- On pushes to the "production" branch
- Weekly on Monday at 6 AM UTC
- Through manual GitHub Actions triggers

Metric| Threshold
SEO| 85% minimum
Accessibility| 80% warning
Best Practices| 75% warning

---

🚀 Deployment

Frontend Applications

Frontend applications are configured for deployment through Vercel.

The deployment workflow supports automatic builds triggered by repository updates.

API Service

The centralized API service is deployed through Google Cloud Run.

cd apps/api

./deploy.sh

---

🔐 Environment Configuration

Environment variables are configured at the workspace root and can be overridden by individual applications.

Root Environment

# Database
MONGODB_URI=mongodb://localhost:27017/tbe-platform

# Authentication
NEXTAUTH_SECRET=your-secret-key
GOOGLE_AUTH_CLIENT_ID=your-google-client-id
GOOGLE_AUTH_CLIENT_SECRET=your-google-client-secret

# External Services
OPENAI_API_KEY=your-openai-key
YOUTUBE_API_KEY=your-youtube-key

# Payments
CASHFREE_CLIENT_ID=your-cashfree-id
CASHFREE_SECRET_KEY=your-cashfree-secret

# Monitoring
NEXT_PUBLIC_SENTRY_DSN=your-sentry-dsn

Security Guidelines

- Never commit ".env.local" or other secret-bearing files.
- Never expose private API keys through client-side environment variables.
- Use environment-specific credentials for development and production.
- Rotate credentials immediately if they are accidentally exposed.
- Validate required environment variables before starting services.

---

🤝 Contributing

Contributions, improvements, and bug fixes are welcome.

Contribution Workflow

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Add or update tests.
5. Validate the build and code quality.
6. Commit your changes.
7. Push your branch.
8. Open a pull request.

Branch Naming

feature/feature-name
fix/bug-description
refactor/module-name
docs/documentation-update
test/test-description

Commit Convention

Prefer descriptive commit messages:

feat: add interview preparation module

fix: resolve authentication redirect issue

refactor: improve shared API utilities

docs: update monorepo setup guide

test: expand quiz API coverage

Development Standards

- Follow existing architectural conventions.
- Prefer reusable shared packages over duplicated implementations.
- Maintain strict TypeScript compatibility.
- Write meaningful tests for new functionality.
- Keep pull requests focused and reviewable.
- Update documentation whenever workflows or architecture change.
- Ensure all relevant CI checks pass before merging.

---

➕ Adding a New Application

To introduce a new application into the TBE ecosystem:

1. Create the application directory under "apps/".
2. Configure its "package.json".
3. Integrate the required shared packages.
4. Add development and build scripts to the root workspace.
5. Configure environment variables and deployment settings.
6. Add appropriate tests.
7. Update the application architecture table and documentation.

---

🐛 Troubleshooting

Dependency or Build Issues

pnpm clean

pnpm install

pnpm build

Port Conflicts

npx kill-port 3000 3001 3002 3003 3004

TypeScript Cache Issues

pnpm clean

pnpm check-types

For application-specific issues, refer to the relevant README or open an issue.

---

📚 Documentation

- Root README: Project overview and development guide
- Individual application READMEs: App-specific architecture and setup
- "apps/testing/README.md": Testing infrastructure and workflows
- "docs/code-stability.md": Refactoring and code stability backlog

---

📬 Support & Community

- Issues: "GitHub Issues" (https://github.com/your-org/tbe-platform/issues)
- Discussions: "GitHub Discussions" (https://github.com/your-org/tbe-platform/discussions)
- Documentation: Application-specific documentation within the repository

---

<p align="center">
  <strong>Built with ❤️ by The Boring Education Team</strong>
</p><p align="center">
  <i>One ecosystem. Multiple journeys. A better way to learn.</i>
</p>