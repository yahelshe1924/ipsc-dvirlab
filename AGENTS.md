# iPSC-DvirLab

Read HANDOVER.md and BACKLOG.md first. Use plain Hebrew for the handover team unless asked otherwise. Explain the expected user-visible result, affected data and rollback. Distinguish code evidence from live settings.

For lab publishing, check the active GitHub identity (dvirlab-sys), commit author privacy and remote separately. Codex sign-in is personal. Never assume browser and Git credentials match. Any push or merge to main can publish to production automatically. Follow DEPLOYMENT.md and verify the exact live revision. Supabase functions and SQL have separate release paths.

- Start with git status -sb. Preserve unrelated edits. Use focused branches (default codex/<topic>). Review the diff. Keep commits, pushes, merges and releases within the requested scope.
- Inspect actual Next.js App Router pages and imports. Check both home and calendar for shared behavior. Read DATABASE.md, SQL and callers before data changes. Keep documentation current.
- Treat unknown environments as production. Check variable names without printing values. Never expose secrets or personal data in chat, logs, fixtures or commits. Keep service credentials server-side. Verify OAuth destinations before login. Use synthetic data and isolated outbound integrations for write tests.
- Never replay schema.sql on an existing project. For live mutations confirm intended scope, target, backup and rollback. Explain affected rows, triggers and external effects first. Do not send test messages or calendar events to real users without explicit authorization.
- For code changes run npm run build with test configuration and check affected routes per DEPLOYMENT.md. No test script is defined. For documentation verify links and diff. Report checks actually run, gaps and follow-up. Log handover changes in BACKLOG.md without personal details.
