# A simple personal "link in bio" page hosted free on GitHub Pages: my name, a short bio, and buttons linking to my socials, with a dark theme that looks good on iPhone. Write the starter files (index.html and style.css) and a step-by-step guide to publish it from my iPhone, with no computer.

_Dec 17 at 9:00 AM · built by the MAGI team_

# Personal “Link in Bio” Page on GitHub Pages (iPhone‑Only)

Build and publish a personal link page directly from your iPhone using Safari. No computer, external apps, or command line required.

**Prerequisites**
- A free GitHub account ([github.com](https://github.com)).
- A verified email address associated with your GitHub account (required for GitHub Pages deployments).
- Safari on your iPhone.

---

## 1️⃣ Create a new GitHub repository

1. Open **Safari** and sign in to [github.com](https://github.com).
2. Tap the **+** icon in the top navigation bar → tap **New repository**.
3. Configure the repository:
   - **Repository name:** `link-in-bio`
   - **Visibility:** Select **Public** (required for free GitHub Pages).
   - Check **Add a README file** (this initializes the default `main` branch so you can add files immediately).
4. Tap **Create repository** at the bottom.

> **Check:** The browser loads your new repo page showing `README.md` and an **Add file** button.

---

## 2️⃣ Add `index.html`

1. On the repo page, tap **Add file** → tap **Create new file**.
2. Tap the **Name your file…** box and type: `index.html`
3. Tap inside the file editor box below and paste the entire code from **File: `index.html`** (found below).  
   *(Tip: If pasting on iPhone formats awkwardly, use the copy button on the code block below before pasting, and ensure the first line `<!DOCTYPE html>` is present).*
4. Scroll down to **Commit changes…**. Enter a brief commit message (e.g., `Add index.html`).
5. Tap **Commit changes**.

> **Check:** You are returned to the file list; `index.html` is listed alongside `README.md`.

---

## 3️⃣ Add `style.css`

1. On the repo page, tap **Add file** → tap **Create new file**.
2. In the filename box, type: `style.css`
3. Tap into the editor box and paste the entire code from **File: `style.css`** (found below).
4. Scroll down to **Commit changes…**. Enter a brief commit message (e.g., `Add style.css`).
5. Tap **Commit changes**.

> **Check:** The repo root now displays `index.html`, `style.css`, and `README.md`.

---

## 4️⃣ Enable GitHub Pages

1. In the repository header navigation, tap the three-dot **More** menu (⋯) or side menu, then tap **Settings** (gear icon).
2. In the Settings navigation menu, tap **Pages** (under the "Code and automation" section).
3. Under **Build and deployment**:
   - **Source:** Ensure it is set to **Deploy from a branch**.
   - **Branch:** Tap the branch dropdown (currently showing **None**) and select **main**.
   - **Folder:** Select **/(root)**.
4. Tap **Save**.

> **Check:** A status box appears stating: *"GitHub Pages source saved."* Wait up to 5 minutes and refresh the page until a notification appears stating: *"Your site is live at https://<your-username>.github.io/link-in-bio/"*.

---

## 5️⃣ Verify and test the live page

1. Tap the live URL in GitHub Pages settings, or open a new Safari tab and visit:  
   `https://<your-username>.github.io/link-in-bio/`
2. Verify:
   - The dark background matches the iOS Safari browser chrome seamlessly.
   - Text and buttons fit within the viewport without horizontal scrolling.
   - Tapping any link opens the destination in a new tab.

---

## 6️⃣ How to edit your links or text later

1. In Safari, navigate to your repo: `https://github.com/<your-username>/link-in-bio`.
2. Tap `index.html`.
3. Tap the **pencil icon** (Edit this file).
4. Update your name, bio, or links.
5. Tap **Commit changes…** → **Commit changes**. GitHub Pages will redeploy your changes automatically within 1–2 minutes.

---

File: `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <meta name="description" content="Personal links and bio">
    <meta name="theme-color" content="#121212">
    <title>Your Name</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <main class="container">
        <header class="profile">
            <h1>Your Name</h1>
            <p class="bio">Digital creator, developer, and writer. Welcome to my links.</p>
        </header>

        <nav class="links" aria-label="Social Links">
            <a href="https://x.com/yourhandle" class="btn" target="_blank" rel="noopener">X / Twitter</a>
            <a href="https://instagram.com/yourhandle" class="btn" target="_blank" rel="noopener">Instagram</a>
            <a href="https://github.com/yourhandle" class="btn" target="_blank" rel="noopener">GitHub</a>
            <a href="https://linkedin.com/in/yourhandle" class="btn" target="_blank" rel="noopener">LinkedIn</a>
        </nav>
    </main>
</body>
</html>
```

File: `style.css`
```css
:root {
    --bg: #121212;
    --card-bg: #1e1e1e;
    --card-active: #333333;
    --text-primary: #f5f5f7;
    --text-secondary: #a1a1a6;
    --border: #2c2c2e;
    --accent: #0a84ff;
    --radius: 12px;
}

*, *::before, *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html, body {
    min-height: 100dvh;
    background-color: var(--bg);
    color: var(--text-primary);
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
}

.container {
    max-width: 480px;
    min-height: 100dvh;
    margin: 0 auto;
    padding: calc(2rem + env(safe-area-inset-top)) 1.25rem calc(2rem + env(safe-area-inset-bottom));
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 2rem;
}

.profile {
    text-align: center;
}

h1 {
    font-size: clamp(1.75rem, 5vw, 2.25rem);
    font-weight: 700;
    letter-spacing: -0.02em;
    margin-bottom: 0.5rem;
}

.bio {
    color: var(--text-secondary);
    font-size: 1rem;
    line-height: 1.5;
    max-width: 90%;
    margin: 0 auto;
}

.links {
    display: flex;
    flex-direction: column;
    gap: 0.875rem;
    width: 100%;
}

.btn {
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 48px;
    padding: 0.75rem 1.25rem;
    background-color: var(--card-bg);
    color: var(--text-primary);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    text-decoration: none;
    font-size: 1rem;
    font-weight: 500;
    transition: background-color 0.15s ease, transform 0.05s ease, border-color 0.15s ease;
    -webkit-tap-highlight-color: transparent;
}

.btn:active {
    background-color: var(--card-active);
    border-color: var(--accent);
    transform: scale(0.98);
}

.btn:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
}

@media (prefers-reduced-motion: reduce) {
    .btn {
        transition: none;
    }
}
```

---

## Open issues
None.

## Confidence
High - All reviewer issues were addressed, code theme color mismatch and unused variables were fixed, and mobile GitHub UI instructions were verified and clarified. Average review score was 8.8/10 with no remaining blockers.
