# Tailsec Brand Guide

## Overview

Tailsec is an open-source security scanner suite designed for developers. The brand communicates trust, technical excellence, and accessibility.

## Logo

### Primary Logo
The Tailsec logo features a shield with a "T" monogram and scan-line effect, representing security scanning.

**Usage:**
- Keep clear space equal to the logo height on all sides
- Minimum size: 24px for digital, 10mm for print
- Use `logo.svg` on dark backgrounds
- Use `logo-dark.svg` on light backgrounds

### Logo Variants
| File | Description | Use Case |
|------|-------------|----------|
| `logo.svg` | Full color logo with gradient shield | Default on dark backgrounds |
| `logo-dark.svg` | Lighter variant | Light backgrounds when needed |

## Colors

### Primary Palette
| Name | Hex | Usage |
|------|-----|-------|
| Background Primary | `#0a0a0f` | Main background (dark theme) |
| Background Secondary | `#111118` | Card/section backgrounds |
| Background Tertiary | `#1a1a24` | Elevated surfaces |
| Accent Primary | `#6366f1` | Primary actions, links, highlights |
| Accent Secondary | `#8b5cf6` | Gradients, secondary accents |

### Severity Color System
Security scanner severity levels with accessibility-compliant contrast:

| Severity | Color | Hex | Background | Use Case |
|----------|-------|-----|-----------|----------|
| Critical | Red | `#ef4444` | `#ef444420` | Critical vulnerabilities |
| High | Orange | `#f97316` | `#f9731620` | High severity issues |
| Medium | Yellow | `#eab308` | `#eab30820` | Medium severity findings |
| Low | Green | `#22c55e` | `#22c55e20` | Low severity items |
| Info | Indigo | `#6366f1` | `#6366f120` | Informational alerts |

### Status Colors
| Name | Hex | Usage |
|------|-----|-------|
| Success | `#22c55e` | Passing tests, resolved issues |
| Warning | `#f59e0b` | Warnings, attention needed |
| Error | `#ef4444` | Failures, critical issues |

## Typography

### Font Families
- **Sans-serif:** Inter (Google Fonts) - Primary UI font
- **Monospace:** JetBrains Mono (Google Fonts) - Code, technical content

### Type Scale
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| H1 | 2.25rem (36px) | 800 | 1.25 |
| H2 | 1.875rem (30px) | 700 | 1.25 |
| H3 | 1.5rem (24px) | 600 | 1.25 |
| H4 | 1.25rem (20px) | 600 | 1.25 |
| Body | 1rem (16px) | 400 | 1.5 |
| Small | 0.875rem (14px) | 400 | 1.5 |
| Code | 0.875rem (14px) | 500 | 1.5 |

### Google Fonts Import
```css
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Inter:wght@400;500;600;700;800&display=swap');
```

## Logo Usage Guidelines

### Do's
- Use the logo on dark backgrounds with sufficient contrast
- Maintain the official aspect ratio (do not stretch)
- Leave clear space around the logo
- Use provided SVG files for scalability

### Don'ts
- Do not modify the logo colors outside brand guidelines
- Do not add effects (shadows, glows) without approval
- Do not place on busy backgrounds without sufficient contrast
- Do not use damaged or cropped versions

## Favicon

The favicon uses the shield icon at multiple sizes:
- `favicon.ico` - Windows/IE multi-size (16x16, 32x32, 48x48)
- `favicon.svg` - Scalable vector source
- `favicon-16.png` / `favicon-32.png` - PNG variants

## Social Assets

### OG Image (1200x630)
- For link previews on social media
- Includes logo, tagline, and feature highlights
- Dark theme with gradient accents

### GitHub Banner (1280x640)
- Organization profile banner
- Shows language support (Go, Python, Ruby, npm)
- Severity color demo at bottom

## Design Principles

1. **Dark-first:** All Tailsec properties use dark theme as default
2. **Developer-focused:** Typography prioritizes readability for code
3. **Severity clarity:** Color system enables instant vulnerability triage
4. **Open source identity:** Accessible, transparent, community-driven
5. **Minimal but distinctive:** Clean, memorable, not cluttered
