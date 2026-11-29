# Team workflow / همکاری گروهی

1. Create or claim an issue; agree on file ownership and acceptance criteria.
2. Branch from updated `main` using `feature/<issue>-<topic>`, `fix/<issue>-<topic>` or `docs/<issue>-<topic>`.
3. Keep each change small and scoped. Coordinate shared core API changes before implementation.
4. Use Conventional Commits, e.g. `feat(core): implement BFS`.
5. Push the branch and open a pull request referencing the issue.
6. Request at least one teammate review. Once CI is implemented, passing checks are required before merge.
7. Prefer squash merge and delete merged feature branches.

Never commit secrets, node_modules, build artifacts or personal IDE files. Do not push directly to main or force-push shared branches. Do not overwrite another teammate's work. Discuss dependency additions and license decisions as a team.
