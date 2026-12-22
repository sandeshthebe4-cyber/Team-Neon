# SAFABIN Waste Management

**Hackathon Milestone 1: front-end prototype**

We are a small team working to prevent pollution and build proper waste management for households, streets and communities.

## What works now
- Front page: introduction, why it matters, how it works, waste categories and scroll arrow
- About Us page with our aim
- Dashboard with a clickable icon taskbar and a screen for each icon
- Profile: photo upload and name, phone, location and email (saved in your browser)

## Phone and computer layouts
There is **one `index.html`** for both. CSS media queries switch the layout by screen width.

| Width | Layout |
|---|---|
| Above 1000px | Dashboard cards side by side, vertical taskbar on the left |
| 701px to 1000px | Dashboard cards stack, taskbar stays on the left |
| 700px and below | Phone layout: taskbar moves to the bottom, content sits above it |

## Run it
Download the files and open `index.html` in a browser. No installation is needed.

## Publish with GitHub Pages
1. Create a public repository and upload `index.html` and `README.md` to its root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. Wait a few minutes for the site link to appear on that page.

## Not built yet (next milestones)
- Scanning items to identify their waste category
- Live map of drop-off points
- Real accounts, sign-in and a database
- Pickups and waste tracking
- Content for the empty dashboard cards

The front page describes some of these features as part of our plan.

Built with HTML, CSS and JavaScript.
