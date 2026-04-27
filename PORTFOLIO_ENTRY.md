# Portfolio Entry: The Flow Co. IV+O2

## Project Overview

**Client:** The Flow Co. IV+O2  
**Industry:** Integrative & Functional Medicine  
**Location:** Mesa, Arizona  
**Project Type:** Full Website Design & Development  
**Website:** theflowcoaz.com

---

## The Client

The Flow Co. IV+O2 is a concierge integrative medical practice founded by Teresa Foster, FNP — a Family Nurse Practitioner with backgrounds in both emergency and functional medicine. Located in Mesa, AZ, the practice specializes in root-cause healing through advanced therapies including IV infusions, hyperbaric oxygen, EBOO, PEMF, and natural cancer support protocols.

Teresa's philosophy: every patient is unique, and healing should be too. The challenge was translating that warmth, expertise, and depth of care into a digital presence that earns trust before a patient ever walks through the door.

---

## The Challenge

Integrative medicine sits at a complex intersection — it needs to feel credible to patients who've exhausted conventional options, calming to those navigating serious diagnoses, and authoritative enough to stand alongside established medical institutions. Cookie-cutter healthcare templates wouldn't cut it.

The practice also offered a wide, nuanced range of treatments — from hyperbaric oxygen and hormone balancing to mistletoe injections and Rife frequency therapy — each requiring its own dedicated page that educates without overwhelming.

---

## Our Approach

### Design: Calm, Trustworthy, Natural

We built the visual identity around a custom **sage green palette** — a deliberate choice. Sage green communicates nature, healing, and calm without the sterility of clinical blues or the aggressive optimism of wellness-brand greens. The full palette (sage-50 through sage-950) gave us expressive range: soft backgrounds for informational sections, deep tones for CTAs, and mid-tones for body content.

Typography uses **Geist Sans** throughout — modern and geometric, readable at all sizes, and free of the fussiness that can undermine medical authority.

The layout puts hierarchy to work: a bold hero surfaces the practice name and primary actions immediately, followed by a trust-building testimonial quote from the founder, then treatment modalities, patient stories, and a location/contact block — walking prospective patients through the full decision journey in one scroll.

### Development: Next.js 15 on a Modern Stack

We chose **Next.js 15** with the App Router for its performance characteristics and flexibility — critical for a content-rich site with 15+ pages. The stack:

- **React 19** — latest concurrent rendering
- **TypeScript** — type safety across all components
- **Tailwind CSS v4** — utility-first styling with a custom design token system
- **shadcn/ui** (Radix UI) — accessible, composable components for navigation, cards, dialogs, and sheets
- **Lucide React** — consistent, clean iconography

The mobile navigation uses a **Sheet component** for a native-feeling slide-in menu on small screens, while desktop gets a full **NavigationMenu** with a treatment dropdown spanning all 11 modalities. The contact bar above the header keeps phone number and address persistently visible on every page.

### Content Architecture

We structured the site to support both discovery and decision-making:

- **Home** — practice overview, treatment grid, conditions treated, why choose us, testimonials, contact
- **Team** — full bios for practitioners, building personal connection before the first appointment
- **Treatments (11 pages)** — Natural Cancer Support, Autoimmunity, Hormone Testing & Balancing, Hyperbaric Oxygen, EBOO Therapy, Vitamin C IV, PEMF, Methylene Blue, Mistletoe Injections, Rife Frequency Therapy, Long Covid & Vaccine Injury
- **Membership** — concierge model explained
- **Book Online** — consultation entry point
- **Legal** — HIPAA Notice, Privacy Policy (essential for medical practices)

Each treatment page is built to educate first, convert second — with clear descriptions, how it works, what to expect, and a persistent CTA to book a consultation.

---

## Results

A professional, calming digital home that reflects the depth and care of the practice itself. The site gives Teresa's patients — many navigating serious health journeys — a resource they can return to, share with family members, and use to prepare for consultations.

Key deliverables:
- 15+ fully built pages across App Router architecture
- Fully responsive across mobile, tablet, and desktop
- Accessible navigation with keyboard and screen reader support via Radix UI primitives
- Custom sage green design system applied consistently site-wide
- Performance-optimized images with `next/image` and eager loading on hero assets
- Foundation ready for Google Analytics, structured data (LocalBusiness schema), and online booking integration

---

## Tech Stack at a Glance

| Layer | Technology |
|---|---|
| Framework | Next.js 15.5 (App Router) |
| UI Library | React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4 |
| Components | shadcn/ui + Radix UI |
| Icons | Lucide React |
| Fonts | Geist Sans / Geist Mono |

---

*The Flow Co. IV+O2 — 560 West Brown Road, Mesa, AZ 85201 — (480) 292-8602*
