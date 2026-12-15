# GitHub Profile Deployment & Backup Guide

This document provides step-by-step instructions to safely deploy the premium profile customization to your GitHub account: **[@saai-codes](https://github.com/saai-codes)**.

---

## 1. Safety Audit & Pre-Flight Status

Prior to file generation, an automated inspection of your GitHub profile and repositories was executed via the GitHub API:

* **Profile Inspected:** `https://github.com/saai-codes`
* **Verified Portfolio:** `https://saaimarale.vercel.app/` (Full Stack Developer & Computer Engineering Student)
* **Profile Special Repository:** `https://github.com/saai-codes/saai-codes`
* **Inspection Result:**
  * The `saai-codes/saai-codes` repository exists.
  * The repository is currently empty (`size: 0`, HTTP 404 on `README.md`).
  * **No existing profile README will be overwritten or destroyed during initial setup.**
* **Credentials & Secrets:**
  * **Zero credentials, tokens, or `.env` files are stored or staged.**
  * Only public, verified repositories and active live demo links are referenced.
  * No external commands were run to modify or push to your remote GitHub account.

---

## 2. Prepared Files Overview

All files are staged inside the `profile/` folder in this workspace:

```text
d:/githu readme/
├── profile/
│   ├── README.md                     # Main GitHub profile README with custom theme
│   ├── assets/
│   │   └── profile-banner.svg        # Custom Dark Navy & Electric Blue SVG banner
│   └── .github/
│       └── workflows/
│           └── snake.yml             # GitHub Actions workflow for contribution snake
└── BACKUP-AND-DEPLOY.md              # This guide
```

---

## 3. Step-by-Step Deployment Instructions

To make this README appear on your public GitHub profile (`https://github.com/saai-codes`), these files must be placed in the **root** of your special `saai-codes/saai-codes` repository.

### Option A: Via Local Git (Recommended)

1. Open your terminal (PowerShell or Git Bash).
2. Clone your profile repository to a temporary folder or open its local copy:
   ```bash
   git clone https://github.com/saai-codes/saai-codes.git
   cd saai-codes
   ```
3. Copy the contents of `d:/githu readme/profile/` into the cloned repository:
   * Copy `README.md` to `saai-codes/README.md`
   * Copy `assets/` to `saai-codes/assets/`
   * Copy `.github/` to `saai-codes/.github/`
4. Stage, commit, and push:
   ```bash
   git add README.md assets/ .github/
   git commit -m "feat: deploy premium navy & electric blue profile README and snake workflow"
   git branch -M main
   git push -u origin main
   ```

### Option B: Via GitHub Web Interface (Drag & Drop)

1. Navigate to [https://github.com/saai-codes/saai-codes](https://github.com/saai-codes/saai-codes) in your browser.
2. If the repository is empty, click **"uploading an existing file"** or **"Add file" > "Upload files"**.
3. Upload the `README.md` file and the `assets` folder containing `profile-banner.svg`.
4. Create the workflow file by clicking **"Add file" > "Create new file"**, naming it `.github/workflows/snake.yml`, and pasting the contents of `profile/.github/workflows/snake.yml`.
5. Click **"Commit changes"**.

---

## 4. Configuring & Testing the Contribution Snake Animation

The contribution snake uses [Platane/snk](https://github.com/Platane/snk) to generate an animated SVG of your GitHub contribution graph.

### Step 1: Enable GitHub Actions Write Permissions (Required)
By default, GitHub Actions workflows have read-only access. You must enable write permissions so the workflow can publish the SVGs to the `output` branch:

1. Go to your repository: [https://github.com/saai-codes/saai-codes/settings](https://github.com/saai-codes/saai-codes/settings)
2. In the left sidebar, click **Actions** &rarr; **General**.
3. Scroll down to **Workflow permissions**.
4. Select **"Read and write permissions"**.
5. Check the box **"Allow GitHub Actions to create and approve pull requests"**.
6. Click **Save**.

### Step 2: Trigger the Workflow
1. Go to the **Actions** tab of `saai-codes/saai-codes`: [https://github.com/saai-codes/saai-codes/actions](https://github.com/saai-codes/saai-codes/actions)
2. In the left workflow list, select **"Generate Contribution Snake"**.
3. Click the **"Run workflow"** dropdown button on the right side and click **"Run workflow"** on branch `main`.
4. Wait approximately 30–60 seconds. Once the run completes with a green checkmark, it will automatically create and publish to the `output` branch.
5. The `README.md` is already configured to automatically fetch the resulting animated SVGs (`github-contribution-grid-snake-dark.svg` and `github-contribution-grid-snake.svg`) using GitHub's dark/light mode `<picture>` tag.

---

## 5. Profile Overview Page Recommendations

> [!NOTE]
> **GitHub Platform Limitations:**  
> A GitHub profile README renders inside the main markdown card on your Overview page. It **cannot** alter GitHub's hardcoded UI elements such as:
> * The left-hand sidebar positioning (avatar, name, bio, follower count)
> * The contribution graph layout and calendar container
> * The pinned repositories card grid layout (limited to a maximum of 6 pinned repositories)

To achieve maximum visual synergy between your new README and your profile page, configure these native profile settings:

### Recommended Profile Settings (`https://github.com/settings/profile`):
* **Name:** `Saai Marale`
* **Bio:** `Full Stack Developer & Computer Engineering Student | Building web apps & AI systems | BUILD. INNOVATE. ENGINEER.`
* **URL:** `https://saaimarale.vercel.app/`
* **Pronouns / Location:** Pune, India

### Recommended Pinned Repositories:
Pin these four verified repositories on your profile to mirror the README showcase:
1. **`shopping-website`** / **`e-commerce-2.0`** &mdash; NEXUS E-Commerce Platform (React, Tailwind CSS, REST APIs)
2. **`Saas-website`** &mdash; NeuraFlow AI Intelligence Platform (Modern CSS, Responsive UI)
3. **`student-management-system`** &mdash; EduPro Institutional Management System (Python, Tkinter, Excel)
4. **`bank-management-system`** &mdash; C++ Systems Banking Engine

---

## 6. Verification & Health Summary

* [x] **Palette Compliant:** Deep Navy (`#0f172a`), Electric Blue (`#1d4ed8`), Highlight Blue (`#3b82f6`), Crisp Off-White (`#f8fafc`).
* [x] **Banner Scalability:** Pure vector SVG (`1200x400` viewBox) rendered with system font fallbacks, gradient lighting, and responsive geometry.
* [x] **Verified Repositories:** All featured projects link to existing public repositories under `@saai-codes`.
* [x] **Verified Live Demos:**
  * `https://saaimarale.vercel.app/` (Portfolio - Status: 200 OK)
  * `https://e-commerce-2-0-theta.vercel.app/` (E-Commerce - Status: 200 OK)
  * `https://mausamdrishti.vercel.app/` (Aura Weather - Status: 200 OK)
  * `https://saas-website-weld.vercel.app/` (NeuraFlow AI - Status: 200 OK)
  * `https://wpd-project2.vercel.app/` (Web Showcase - Status: 200 OK)
* [x] **Safe Fallbacks:** Engineering KPI matrix displays static verified metrics, ensuring no broken UI if third-party stat cards face rate-limiting.
