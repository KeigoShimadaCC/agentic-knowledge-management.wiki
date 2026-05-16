# Career Artifacts

Career artifacts are first-class objects derived from projects.

| Artifact | Table | Key Fields |
| --- | --- | --- |
| Project | `projects` | `role`, `organization`, `problem`, `actions`, `results`, `metrics`, `skills`, `status`, `confidence`, `extracted_from`. |
| Resume bullet set | `resume_bullet_sets` | `project_id`, `target_role`, `emphasis`, `count`, `bullets`, `agent_run_id`, `prompt_version`. |
| Interview story | `interview_story_records` | `project_id`, `question_type`, `target_role`, `max_words`, `word_count`, `story`, `agent_run_id`, `prompt_version`. |

Generated artifacts persist only when the user or agent saves them. The UI supports preview, save, delete, Markdown/PDF export, and copy-to-clipboard.
