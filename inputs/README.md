# outputs/ — the stores

Each agent writes its result here; the next agent reads it. The Librarian writes
`00_source_registry.md` once for the whole corpus. Everything else is written per capability
in `outputs/<capability>/` (start with `registration`). See the run order and gate protocol in
the repo root `CLAUDE.md`. Everything here is meant to be diffed in git and inspected at each gate.
