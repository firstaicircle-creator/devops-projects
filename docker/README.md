# Docker projects

One storyline: a small **Revision Quiz** app that serves self-test questions, grown one Docker idea at a time.

| # | Project | What gets built | Docker ideas | Status |
|---|---|---|---|---|
| 01 | Notes shelf | Serve PDF notes with `nginx:alpine` from a read-only bind mount | run, ports (host:container), bind mounts | Planned |
| 02 | Quiz API in a box | Small Python API returning a random question as JSON, with its own Dockerfile | build, tags, layers, CMD vs ENTRYPOINT | Planned |
| 03 | One image, many topics | `QUIZ_TOPIC` picks the question set; DB password read from a file | env vars, `--env-file`, secret files | Planned |
| 04 | Lean and safe | Multi-stage build, slim base, non-root user, health check, image scan; size before and after | image size, security defaults | Planned |
| 05 | Scores that survive | Postgres keeps quiz scores in a named volume; backup and restore | volumes | Planned |
| 06 | Front door | nginx reverse proxy in front of two API copies on a user-defined network | networks, DNS by name | Planned |
| 07 | One file to run it all | Projects 05-06 as `compose.yaml` with `.env`, health-based startup, a debug profile | Compose | Planned |
| 08 | Ship it | GitHub Actions builds and pushes to GitHub Container Registry with version tags | registry, CI | Planned |
| 09 | Break it, fix it | Break each project on purpose; record symptom, cause and fix | troubleshooting | Planned |

`notes/` holds my own revision notes for this topic.
