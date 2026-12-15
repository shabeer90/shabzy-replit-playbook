# Personal Website

- **What it is:** a public portfolio built and deployed as a Replit static artifact.
- **Stack:** React, TypeScript, Vite, Tailwind CSS and static prerendering.
- **Where it runs:** Replit.
- **Dates:** June to December 2026.
- **Evidence:** local source, Git history and a browser trace against the built artifact. Source PR #1 also records a live-host redirect check; other deployment behaviour remains unverified.

## 1. Replit's dev workflow can hide hydration failures

- **When:** Sep 2026
- **Kind:** Went wrong
- **Repeat of:** impact-connect lesson 1
- **What happened:** the Replit dev workflow used client-only rendering, while the published artifact contained prerendered HTML. In the built site, a lazy route's client Suspense fallback replaced that HTML during hydration. The skip link and Suspense boundaries were aligned between server and client.
- **Impact:** hydration recovery replaced the rendered page and caused a recorded layout shift. Matching both trees removed the recovery error and shift.
- **Evidence:** commit `1b5b42c`; `src/entry-server.tsx` and `src/main.tsx`. A browser trace against the built site showed the mismatch and layout shift; it does not establish that the reviewed change was deployed live.
- **Home:** [PLAYBOOK rule 17](../PLAYBOOK.md#the-rules), and the hydration check in the [`release` skill](../template/.agents/skills/release/SKILL.md).

## 2. Verify Replit redirects on the live host

- **When:** Jun–Dec 2026
- **Kind:** Went wrong
- **What happened:** A blanket production rewrite was removed from `.replit-artifact/artifact.toml`, but a later live check found that `public/_redirects` still did not create the expected WordPress 301s. Replit deployment rewrites keep the original URL; they are not HTTP redirects.
- **Impact:** Removing an app-level rewrite did not prove that old URLs redirected on the published site. Verify the live HTTP status and use hosting that supports 301s when they are required.
- **Evidence:** commits `3fd5ecd` and `a4f85f5`; `.replit-artifact/artifact.toml`, `public/_redirects`, source PR #1 and [Replit's static deployment documentation](https://docs.replit.com/features/deployment-customization/static-deployments-advanced).
- **Home:** [PLAYBOOK rule 17](../PLAYBOOK.md#the-rules), and the static-artifact check in the [`release` skill](../template/.agents/skills/release/SKILL.md).
