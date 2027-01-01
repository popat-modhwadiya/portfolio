# Popat Modhwadiya — Portfolio

A static site: `index.html`, `styles.css` and `favicon.svg`. No build step needed.

## Edit
- Text: open `index.html`. Each section starts with a comment like `<!-- SKILLS -->`.
- Colors: change the variables at the top of `styles.css`. The site is light mode only.
- Skills: keep only what you can defend in an interview. Add new ones (Java, Spring Boot...) as you learn them.

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. On vercel.com: **Add New → Project**, import the repository.
3. Framework preset: **Other**. Leave the build command and output directory empty. Click **Deploy**.
4. Add your domain: **Project → Settings → Domains → Add**, then set the DNS records
   Vercel shows you at your domain registrar.

Or with the Vercel CLI, from this folder: `npx vercel` (then `npx vercel --prod`).
