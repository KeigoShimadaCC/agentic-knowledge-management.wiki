# Career Memory

Career memory turns project evidence into structured project records, resume bullets, and interview stories.

## Core Objects

| Object Kind | Table | Purpose |
| --- | --- | --- |
| `project` | `projects` | Structured project memory with role, organization, problem, actions, results, metrics, skills, status, confidence. |
| `resume_bullet_set` | `resume_bullet_sets` | Saved generated bullets for a project and target role. |
| `interview_story` | `interview_story_records` | Saved STAR story for a project and question type. |

## Evidence

Project evidence uses graph edges, especially `belongs_to_project`. `EvidencePanel` and MCP tools can link and unlink objects from projects.

## Interfaces

| Surface | Examples |
| --- | --- |
| REST | `/api/v1/projects`, `/api/v1/ai/extract-project`, career artifact endpoints |
| Web | `/app/projects`, `/app/projects/[id]`, `ProjectView`, `ResumeBulletsPanel`, `InterviewStoryPanel` |
| MCP | `get_project`, `list_projects`, `create_project`, `link_to_project`, `generate_and_save_resume_bullets` |

AI generation requires `OPENAI_API_KEY`; CRUD and evidence linking work offline.
