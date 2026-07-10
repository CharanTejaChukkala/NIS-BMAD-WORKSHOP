# Jira Push — Attachment Checklist

**Why this exists:** the Atlassian connector available in this workspace can create/edit issues and add
comments, but has **no file-attachment upload capability**. Native `.md` attachments must be uploaded in
the **Jira UI** (Epic → Attach → select files). This checklist makes that a 2-minute step per epic.

All files below live in this folder (`outputs/registration/epics-stories/jira/_attachments/`). Each epic's
`_EPIC.md` also carries the same list in its `## Attachments` section.

## Per-epic upload list

| Epic (folder) | Files to attach |
|---------------|-----------------|
| **foundation** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, Solution_Design, EXPERIENCE, DESIGN |
| **employer** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, EXPERIENCE, DESIGN |
| **employed-person** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, EXPERIENCE, DESIGN |
| **officer** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, EXPERIENCE, DESIGN |
| **documents-tracking-notifications** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, EXPERIENCE, DESIGN |
| **selfemployed-vc-credential** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, EXPERIENCE, DESIGN |
| **platform-ops** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, Solution_Design, EXPERIENCE |
| **nims-coexistence** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, Solution_Design |
| **quality-nfr** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design, EXPERIENCE |
| **verify-instrument** | SPEC, glossary, prd, ARCHITECTURE-SPINE, Interface_Data_Design |

## File sizes (all well under Jira's default 10 MB limit)

| File | Size |
|------|------|
| prd.md | 42 KB |
| ARCHITECTURE-SPINE.md | 29 KB |
| EXPERIENCE.md | 21 KB |
| Solution_Design.md | 15 KB |
| Interface_Data_Design.md | 13 KB |
| SPEC.md | 12 KB |
| glossary.md | 5 KB |
| DESIGN.md | 3 KB |

## Manual push steps (per epic)

1. Create the epic in Jira (or open the existing one) in project **GNP1**.
2. Epic → **Attach** → select the files listed for that epic from this folder.
3. Confirm the count matches the table above.

## What I *can* do via the connector (if you want it)

- Create the 10 epics + ~80 stories as Jira issues (summaries/descriptions/labels/priority already in each `.md`).
- Embed each epic's attachment list as the epic **description or a comment** (links/names, not the files themselves).
- This does NOT replace the manual file upload above — it just gets the issues + the manifest into Jira.
