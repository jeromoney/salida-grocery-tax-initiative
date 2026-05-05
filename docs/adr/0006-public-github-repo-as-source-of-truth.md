# Public GitHub Repository as Single Source of Truth

The campaign's Audit Trail, AI conversations, petition drafts, fiscal analyses, op-ed drafts, ADRs, and CONTEXT document all live in a single public GitHub repository. The voter-facing campaign website is rendered from the same repo via GitHub Pages, eliminating any divide between the source of truth and the public artifact.

We chose this over a conventional marketing-site-plus-separate-document-store because the campaign's distinguishing public claim is radical transparency about an AI-authored ballot measure, and a Git commit history is the strongest possible evidence of that claim — every prompt, decision, and edit is timestamped, attributable, and immutable in a way no CMS can match. A static site generator (MkDocs Material or Astro) produces a voter-friendly rendered experience from the Markdown source with minimal effort, so polish is not sacrificed. Co-locating everything in one repo also eliminates the synchronization burden a solo organizer would otherwise carry between marketing site and document workspace.

## Consequences

- The repo's Git history becomes part of the campaign's credibility — force-pushes, history rewrites, or amended commits would undermine the transparency claim. Treat the main branch as append-only.
- The originator must maintain enough Git fluency to commit, push, and review PRs (or rely on Claude to perform those operations on direction). This is a real ongoing dependency.
- "Sensitive items" (legal review of edge cases, donor strategy if any) cannot live in the public repo. A separate private repo or document store is needed for those, with a clear policy on what stays out and why.
- Any future migration off GitHub (e.g., to GitLab or self-hosted Gitea) is feasible technically but loses the public commit trail's continuity unless the full history is preserved on the new host.
- The repo becomes a shareable artifact in itself — press can be pointed directly at it, supporters can fork it, and the structure (CONTEXT, ADRs, decision log) becomes a template other campaigns could replicate.
