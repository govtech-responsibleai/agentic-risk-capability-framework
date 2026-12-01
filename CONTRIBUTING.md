# Contributing to the ARC Framework

The ARC risk register is a living document. We welcome new risks, new controls, corrections, better sources, and crosswalks to other frameworks.

## What makes a good entry

- **A risk** must be supported by academic research or a documented industry incident — not an opinion piece. It arises from one or more *elements* (a component, a design element, or one or more capabilities), has one *failure cause*, and results in one or more *harms*. If it lists several capabilities, it applies only when a system has all of them.
- **A source has a title, a link and a kind.** Write each source of a risk as `title`, `url` and `kind`, where the kind says what the source shows: `incident` (something that happened in a system in use), `vulnerability` (a flaw found in a named product that is in use, with no confirmed damage), `research` (a study, benchmark, evaluation or demonstration under test conditions), `guidance` (a standard, regulation, framework or official guidance) or `commentary` (an explanation, opinion or announcement that is none of these). Use the title the source gives itself. Guidance and commentary alone do not support a risk.
- **A control's reference has a title and a link.** Write each reference of a control as `title` and `url`, with no kind. Use the title the page gives itself; where that is a bare section name such as "Tools" or "Authorization", put the name of the publication in front. A link carries the same title wherever it appears in the register.
- **A risk's description covers that risk alone.** A comparison with a neighbouring risk goes in `related`, which maps the other risk's ID to one or two sentences that name it and say how the two differ. Enter it on both risks.
- **A control** must be actionable, composable, and measurable: say what to do, to what, and how one would check it was done. Map it to at least one risk. Level 0 is reserved for controls that must be adopted as-is wherever the risk applies, with no legitimate exception.
- **IDs are never reused.** Take the next free `RISK-###` / `CTRL-####`. To retire or merge an entry, keep it and add `superseded_by`.

## Where things live

| Path | Contents |
| --- | --- |
| `arc-risk-register/risks.yaml`, `controls.yaml` | the register (source of truth for the site and ARCvisor) |
| `arc-risk-register/capabilities.yaml`, `components.yaml`, `design.yaml`, `harms.yaml` | the elements and harm categories |
| `arc-risk-register/crosswalk_references.yaml` | external frameworks and their valid IDs |
| `arc-risk-register/register.yaml` | register version and release date |
| `scripts/validate_risk_register.py` | validator (run by the build and by CI) |
| `scripts/build_risk_register.py`, `scripts/mkdocs_hooks.py` | generate the site's register JSON, Crosswalks page, and full-text register from the YAML on every site build — they are **not committed**, so there is nothing to regenerate |
| `docs/` | the MkDocs site; `app/` | ARCvisor |

Crosswalk IDs must be quoted strings (`- "2.10"`, not `- 2.10`).

## Workflow

```bash
pip install -r requirements.txt            # site + scripts
python scripts/validate_risk_register.py   # must report 0 errors
mkdocs build --strict                      # validates again, generates the register's site pages; must build with no warnings
pip install -r app/requirements.txt && python app/tests/test_smoke.py   # if you touched the app or the register schema
```

1. Branch from `dev` (the integration branch), not from `main`.
2. Open a pull request against `dev`. CI runs the validator, builds the site strictly (an invalid register fails the build), and runs the ARCvisor smoke test. Describe *why* the change is right — for a risk, cite the evidence; for a control, say which risk it mitigates and why at that level.
3. Maintainers merge into `dev`; periodically `dev` is released to `main` via a pull request, which deploys the site and is tagged `v<version>`. Bump `register.yaml` and add a changelog entry (`docs/arc_framework/changelog.md`) in the PR that changes register content: MAJOR for model changes, MINOR for entries added/retired/re-tiered/re-mapped, PATCH for wording.

If you would rather describe a proposal than draft it, open an issue.
