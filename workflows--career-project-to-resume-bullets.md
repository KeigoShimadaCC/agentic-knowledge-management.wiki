# Career Project to Resume Bullets Workflow

## Goal

Use a career project and linked evidence objects to generate evidence-backed resume bullets, then save them as durable artifacts.

## Entry Points

| Surface | Entry point |
| --- | --- |
| UI | `/app/projects` and project detail components. |
| Frontend API | `listProjects`, `createProject`, `extractProject`, `generateResumeBullets`, `saveResumeBulletSet`, `listResumeBulletSets`. |
| REST | `POST /api/v1/projects`, `POST /api/v1/ai/extract-project`, `POST /api/v1/ai/generate-resume-bullets`, `POST /api/v1/projects/{project_id}/resume-bullet-sets`. |
| MCP | `get_project`, `get_project_evidence`, `generate_and_save_resume_bullets`. |

## Data Flow

```mermaid
flowchart LR
  Evidence[Page/source/chat evidence] --> Edge[belongs_to_project edge]
  Edge --> Project[objects + projects]
  Project --> CareerAI[career_ai_service.py]
  Evidence --> CareerAI
  CareerAI --> AgentRun[agent_runs]
  CareerAI --> Draft[GenerateResumeBulletsResponse]
  Draft --> Save[career_artifact_service]
  Save --> Artifact[objects + resume_bullet_sets]
  Artifact --> Reindex[reindex_service]
```

## Persisted State

| State | Location |
| --- | --- |
| Project | `objects.kind="project"`, `projects` |
| Evidence links | `edges.kind="belongs_to_project"` |
| Generated draft | API response with bullets, evidence object IDs, confidence, metrics cited |
| Saved artifact | `objects.kind="resume_bullet_set"`, `resume_bullet_sets` |
| Audit/provenance | `agent_runs`, optional `prompt_version` |

## Trust Boundaries

Evidence snippets are user-provided or extracted content. Resume bullets are AI-generated drafts and must preserve evidence object IDs. Saved bullet sets are durable generated artifacts, not verified employment records.

## Related Tests

```bash
cd tests && PYTHONPATH=../services/api uv run pytest api/test_projects.py api/test_career_ai.py api/test_career_artifacts.py -v
pnpm test:web
```

## Modification Entry Points

Change project persistence in `services/api/app/services/project_service.py`, generation in `services/api/app/services/career_ai_service.py`, prompts in `career_ai_prompts.py`, artifact saving in `career_artifact_service.py`, and project UI in `apps/web/src/components/projects`.
