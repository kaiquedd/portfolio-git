# Portfolio GitHub Pages Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish Kaique Araújo Xavier's responsive personal portfolio on GitHub Pages and satisfy Activity 7's repository, content, styling, and browser-validation checklist.

**Architecture:** Build a static page with semantic HTML in the repository root and a separate stylesheet. Publish from `main` at the root; add and verify the HTML before adding CSS in a second commit, then confirm Pages updates automatically.

**Tech Stack:** HTML5, CSS3, GitHub repository contents, GitHub Pages.

**Spec:** `docs/superpowers/specs/2026-12-10-portfolio-github-pages-design.md`

## Global Constraints

- Keep `index.html` and `style.css` in the repository root.
- Use `lang="pt-BR"`, semantic landmarks, descriptive links, visible keyboard focus, and responsive layout.
- Use no framework, JavaScript, or external dependencies.
- Use the user-approved Portuguese biography, public GitHub profile, authorized email contact, and only the three selected project repositories.
- Publish from `main` and the repository root at `https://kaiquedd.github.io/portfolio-git/`.
- Add CSS in a separate commit and verify the resulting Pages update in a browser.

## Review Focus

- At narrow viewport widths, all sections and project links remain readable without horizontal scrolling; verify on a mobile-sized browser window.
- The email link uses the exact address supplied by the user and appears only in the Contact section; inspect the rendered link target.
- Project links point to `labprog2-agritech-analysis`, `Analise-de-Dados`, and `Project-FAPEMING`; open each link in a browser.
- Keyboard navigation reaches every project and contact link and shows a visible focus indicator; verify with Tab and Shift+Tab.
- The CSS file loads after the styling commit and respects reduced-motion preference; inspect the page after the commit and test with reduced motion enabled if animation is present.

---

### Task 1: Add the portfolio content

**Files:**
- Create: `index.html`

**Interfaces:**
- Produces: A self-contained Portuguese portfolio document at the repository root, ready to be served by GitHub Pages.

- [ ] **Step 1: Create the semantic page content**

Add document metadata and sections for introduction, biography, projects, and contact. Use Kaique's approved name and facts, the three selected repository links, the public GitHub profile, and the email supplied for publication. Do not add an unapproved phone number, social profile, job title, or experience claim.

- [ ] **Step 2: Verify the committed source**

Fetch `index.html` from `main` and confirm the page includes the required sections and all three exact project URLs.

- [ ] **Step 3: Commit the HTML**

```text
docs: add portfolio page content
```

---

### Task 2: Enable Pages and validate the first publication

**Files:**
- Modify: GitHub Pages configuration for `kaiquedd/portfolio-git`

**Interfaces:**
- Consumes: `index.html` from Task 1.
- Produces: A public Pages deployment from `main` at the repository root.

- [ ] **Step 1: Select the Pages source**

In repository Settings → Pages, select deployment from branch `main` and folder `/(root)`.

- [ ] **Step 2: Verify the first publication**

Open `https://kaiquedd.github.io/portfolio-git/` in a browser and confirm the HTML content appears and the links are present.

---

### Task 3: Add responsive styling and verify automatic update

**Files:**
- Create: `style.css`
- Modify: `index.html` to link `style.css`

**Interfaces:**
- Consumes: The semantic section structure from Task 1.
- Produces: A responsive, accessible light visual treatment with deep blue, blue-gray, and petrol-green colors.

- [ ] **Step 1: Link the stylesheet**

Add a root-relative stylesheet reference in the document head.

- [ ] **Step 2: Implement the approved visual layout**

Style the introduction, biography, project rows, and contact section using the approved palette. Keep the content left-aligned, stack sections on narrow screens, show visible focus, and avoid decorative motion.

- [ ] **Step 3: Commit the styling update**

```text
style: add responsive portfolio styling
```

- [ ] **Step 4: Verify the automatic Pages update**

Refresh the public site after the Pages deployment completes. Confirm the stylesheet is loaded, narrow layouts remain readable, keyboard focus is visible, and all content and links still work.
