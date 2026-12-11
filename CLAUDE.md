# Notes for Claude

## Hosting and deploys

- Never use Netlify for this project: no Netlify sites, deploys, previews,
  CLI, MCP tools or Agent Runner. This is the owner's standing rule for all
  of their projects.
- The live site (www.mozumderbd.net) deploys to GitHub Pages from `main`
  through `.github/workflows/deploy.yml`. For previews, share a branch or
  screenshots instead.
