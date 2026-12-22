# Resume data models

Canonical TypeScript schema for resume content stored in static data files (for example JSON under `src/`). The UI resolves `iconKey` and `SocialLink.platform` in components instead of embedding SVG or icon markup in data.

## Entity overview

```mermaid
flowchart LR
  ResumeData --> Profile
  ResumeData --> Experience
  ResumeData --> PortfolioItem
  ResumeData --> Skill
  ResumeData --> Certification
  ResumeData --> Education
  Experience --> ExperienceRole
  Experience --> Skill
  Experience --> Certification
  PortfolioItem --> PortfolioMaterial
  PortfolioItem --> Skill
  Certification --> Skill
```

`skillIds` and `certificationIds` reference `Skill.id` and `Certification.id` by string; they are not nested objects in experience or portfolio items.

## Dates and profile

```typescript
export type IsoDate = string; // e.g. "2026-08" or "2026-08-31"

export interface DateRange {
  start: IsoDate;
  end?: IsoDate; // Omit or undefined when current / ongoing
  isCurrent?: boolean;
}

export interface SocialLink {
  platform: "github" | "linkedin" | "x" | "website" | "email" | "other";
  label: string;
  url: string;
  iconKey?: string;
}

export interface MediaAsset {
  url: string;
  alt: string;
  posterUrl?: string; // Useful if the banner is a video or lazy-loaded 3D scene
}

export interface Profile {
  name: string;
  headline: string;
  summary: string;
  location?: string;
  email?: string;
  profilePicture?: MediaAsset;
  backgroundBanner?: MediaAsset;
  resumePdfUrl?: string;
  socials: SocialLink[];
}
```

## Experience

```typescript
export type EmploymentType =
  | "full-time"
  | "contract"
  | "internship"
  | "freelance"
  | "part-time"
  | "remote";

export interface ExperienceRole {
  title: string;
  dates: DateRange;
  responsibilities: string[];
  highlights?: string[];
}

export interface Experience {
  id: string;
  slug: string;
  company: string;
  location?: string;
  employmentType?: EmploymentType;
  dates: DateRange; // Overall span at the company
  summary?: string;
  roles: ExperienceRole[]; // Supports promotions cleanly without parallel arrays
  skillIds: string[];
  certificationIds?: string[];
  featured?: boolean;
  order?: number;
}
```

## Portfolio

```typescript
export type PortfolioCategory =
  | "project"
  | "achievement"
  | "hackathon"
  | "open-source";

export type MaterialKind =
  | "demo"
  | "repo"
  | "slides"
  | "paper"
  | "video"
  | "model-3d"
  | "image"
  | "certificate-file";

export interface PortfolioMaterial {
  id: string;
  title: string;
  description?: string;
  kind: MaterialKind;
  url: string;
  previewPosterUrl?: string; // Useful for 3D scenes, videos, or heavy assets
  iconKey?: string; // Mapped in UI rather than storing raw SVG in data
}

export interface PortfolioItem {
  id: string;
  slug: string;
  title: string;
  summary: string;
  category: PortfolioCategory;
  role?: string;
  company?: string;
  dates: IsoDate | DateRange;
  highlights?: string[];
  repoUrl?: string;
  liveUrl?: string;
  materials: PortfolioMaterial[];
  skillIds: string[];
  featured?: boolean;
  order?: number;
}
```

## Skills and credentials

```typescript
export type SkillCategory =
  | "frontend"
  | "backend"
  | "3d-graphics"
  | "tooling"
  | "cloud"
  | "ai-local"
  | "domain";

export type SkillProficiency = "core" | "working" | "familiar";

export interface Skill {
  id: string;
  title: string;
  description?: string;
  category: SkillCategory;
  tags: string[];
  iconKey?: string;
  proficiency?: SkillProficiency;
  order?: number;
}

export interface Certification {
  id: string;
  title: string;
  issuer: string;
  description?: string;
  issueDate: IsoDate;
  expiresDate?: IsoDate;
  credentialId?: string;
  credentialUrl?: string;
  filePath?: string; // Local PDF/image path if hosted in /public or assets
  skillIds: string[];
}
```

## Education

```typescript
export interface Education {
  id: string;
  institution: string;
  degree: string;
  field: string;
  location?: string;
  dates: DateRange;
  highlights?: string[];
}
```

## Root aggregate

```typescript
export interface ResumeData {
  profile: Profile;
  experiences: Experience[];
  portfolio: PortfolioItem[];
  skills: Skill[];
  certifications: Certification[];
  education: Education[];
}
```