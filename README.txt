VILLAINS SITE
=============
Files:  index.html  members.json  assets/logo.png  assets/banner.jpg

1. The banner is built into index.html, so the page works on its own.
   Optional: add assets/logo.png for the nav bar. To change the banner later, ask Claude.
2. Edit DISCORD_INVITE at the top of the script in index.html.
3. Edit members.json to change the roster. Roles: Leader, Officer, Member.
4. APPLY_ENDPOINT: a URL that accepts a JSON POST
   {discord, ign, age, games, why}. Use a free Cloudflare Worker that forwards
   it to a Discord webhook, so the webhook URL stays secret.
5. Deploy: upload the folder to GitHub, then connect the repo to
   Cloudflare Pages / Netlify / GitHub Pages.
