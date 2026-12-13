# GitHub Social Preview Specification

## Overview

This document specifies the GitHub social preview image for the XennDo repository (https://github.com/Xen-Zeru/XennDo). The social preview appears when the repository link is shared on social media, in chat, and on GitHub's repository listing.

## Requirements

| Property | Value |
|----------|-------|
| Dimensions | 1280 × 640 pixels |
| Format | PNG |
| Aspect ratio | 2:1 |
| Background color | `#007F75` (XennDo teal) |
| Primary text | "XennDo" |
| Tagline | "Plan your day. Get it done." |
| Icon | Existing app icon from `ios/Branding/AppIcon.svg` |

## Design Specification

### Layout

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   [App Icon]  XennDo                                        │
│                  Plan your day. Get it done.               │
│                                                             │
│                  Offline-first personal task planner       │
│                  Android • Flutter • Material 3            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Teal | `#007F75` | Background, icon fill |
| White | `#FFFFFF` | Text, icon stroke |
| Dark gray | `#333333` | Secondary text |

### Typography

- **XennDo:** Bold, 96pt, white, left-aligned with icon
- **Tagline:** Regular, 48pt, white, below title
- **Subtitle:** Regular, 32pt, white/opacity 0.9, below tagline

### Icon Placement

- App icon (from `ios/Branding/AppIcon.svg`) rendered at 120 × 120px
- Positioned to the left of the title text
- White stroke preserved from the source SVG

## How to Upload to GitHub

GitHub social preview images cannot be set via command line or API. Upload manually:

1. Go to https://github.com/Xen-Zeru/XennDo/settings
2. Click **"General"** in the left sidebar
3. Scroll to the **"Social preview"** section
4. Click **"Edit"** or **"Upload image"**
5. Select the 1280 × 640 PNG file
6. Click **"Save changes"**

## Source Assets

- App icon SVG: `ios/Branding/AppIcon.svg`
- Brand color: `#007F75` (used throughout the app's Android resources)
