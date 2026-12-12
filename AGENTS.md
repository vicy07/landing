# Public-site repository policy

This repository is deployed directly to a public website. Treat every tracked
file as public: it may be reachable from the live site and is visible in the
public Git history.

Do not add internal notes, decision records, research, drafts, prompts,
credentials, customer information, analytics exports, or other material that
is not intended for public viewing. Keep such material in an appropriate
private repository or workspace instead.

Only add content that is deliberately intended to be published as part of the
site. Before committing a new file, verify that both its content and its path
are safe to expose publicly.

Public profiles should emphasise relevant expertise, selected outcomes and service fit rather than a complete CV. Keep detailed career chronology, dated credentials, private contact information, internal project details and private infrastructure configuration outside this repository. Preserve public contact aliases, LinkedIn, structured metadata and llms.txt as intentional discovery channels.

Frontend dependency policy: keep the landing pages static and free of executable third-party JavaScript. utilities.css is a local stylesheet covering the existing utility classes; when adding classes, add their static CSS rules (including responsive and interaction variants) or use brand.css. Load utilities.css before brand.css. Preserve the non-executable JSON-LD metadata. Verify mobile and desktop layouts after changes.
