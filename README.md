# KSTORM

Kahoot flood engine. Single-file GitHub Pages deployment.

## Deploy

1. Create a new GitHub repo (can be private)
2. Upload `index.html` to the root
3. Go to **Settings → Pages → Source: Deploy from branch → main / root**
4. Wait ~30 seconds — your site is live at `https://<username>.github.io/<repo>/`

## Usage

| Field | What it does |
|---|---|
| Game PIN | The Kahoot game code |
| Name Prefix | Bots join as `prefix1`, `prefix2`, … |
| Bot Count | 1–100 |
| Auto-Answer | Bots pick a random answer on each question |

Hit **Launch Bots**. A **Disconnect All** button appears immediately.  
When the lobby is full, a banner tells you — no more bots attempt to join.

## CORS note

Kahoot's session API may block cross-origin requests.  
If bots fail to connect, install the [Allow CORS](https://chrome.google.com/webstore/detail/allow-cors/lhobafahddgcelffkeicbaginigeejlf) Chrome extension and retry.  
The tool automatically falls back to `corsproxy.io` if the direct request fails.

## Notes

- Bots are staggered 200ms apart to reduce rate-limit hits
- 100 bots is the UI cap; the underlying engine has no hard limit
- Auto-answer picks randomly — it won't win, but it fills answers
- No server-side component; runs entirely in the browser
