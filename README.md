# Retail401k – Price It Now (CLEAN MINIMAL)

**Upload the CONTENTS of this folder to your GitHub repo root.** You should see at the repo root:
- index.html
- src/
- api/
- package.json
- vercel.json
- vite.config.ts
- tsconfig.json
- tailwind.config.cjs
- postcss.config.cjs

`index.html` references entry as: `<script type="module" src="./src/main.tsx"></script>`

### After deploy
- Replace `src/PriceItNow.tsx` with your full calculator code (from ChatGPT canvas) and commit.
- Add env vars in Vercel: SENDGRID_API_KEY, FROM_EMAIL, TEAM_EMAIL, then Redeploy.