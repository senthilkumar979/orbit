# Orbit — LinkedIn Relationship CRM

A static, client-side CRM dashboard built from LinkedIn data exports. Designed for GitLab Pages and inspired by the density and polish of modern CRMs such as Attio and HubSpot.

## Features
- 9,338 consolidated contact records from the two supplied LinkedIn exports.
- Global and table search; filters by company, position and relationship stage.
- Contact drawer with LinkedIn profile link, available email, company, role, connection date and message metadata.
- Relationship pipeline: New, Engaged, Relationship, Priority.
- Private notes and relationship stages saved in browser `localStorage`.
- Company directory, recent activity and data completeness insights.
- CSV export of all contacts or filtered results.
- Manual contact creation.
- No delete controls. Imported records are retained; no destructive actions are implemented.
- Responsive layout for desktop, tablet and mobile.

## Data handling
The app is static. The JSON file is served as a static asset and loaded in the browser. No backend, analytics or third-party CRM service is used. Relationship stages and notes are stored only in the current browser profile. Clearing browser storage will clear those locally-entered annotations, not the bundled import.

For privacy, full LinkedIn message bodies are not bundled. Only per-contact message counts, latest-message timestamps and a short latest-message preview are included. The two exports are merged as a union for contacts and invitations; company follows are unioned. The supplied LinkedIn exports remain unchanged.

## Run locally
Open `index.html` through a local static server (not `file://`), e.g.:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy to GitLab Pages
1. Create a GitLab repository and push the contents of this folder.
2. Keep `index.html`, `styles.css`, `app.js`, and `data/` at the repository root.
3. `.gitlab-ci.yml` is included. GitLab Pages will publish the static files automatically.
4. In GitLab, open **Deploy > Pages** to get the published URL.

## Important
The export contains personal data. Keep the repository **private** unless you intentionally want all included contact information publicly accessible. GitLab Pages for a public project can expose the bundled JSON to anyone. Consider GitLab access controls or encrypting / minimizing the dataset before making it public.
