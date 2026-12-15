# Contributing to Husky Robotics PedroPathing

Use branches and pull requests so teammates can review changes and recover earlier versions. Ask a coach if you are unsure whether a change belongs in this library fork or the FTC robot-code repository.

## Before you start

- Sign in to GitHub and confirm you can access the Husky Robotics FTC organization and this repository. Ask a coach to arrange write access if needed.
- Check open branches and pull requests to avoid editing the same task.
- Read the relevant [PedroPathing documentation](https://pedropathing.com/).
- Never commit passwords, tokens, Wi-Fi details, private student information, or other secrets.

## Student workflow with GitHub Desktop

1. Clone `Husky-Robotics-FTC/Husky-PedroPathing` using **Open with GitHub Desktop**.
2. Select **Fetch origin** and update local `main` before starting work.
3. Create a branch from `main` for one task, such as `docs/alignment-notes` or `fix/pose-reset`.
4. Make a focused change and inspect the changed-files list.
5. Commit with a clear message, such as `docs: explain pose reset`.
6. Select **Push origin**, then open a pull request into this repository's `main`.
7. Explain what changed, why, and how it was checked. Ask a teammate or coach to review it.
8. Respond to review comments and merge after approval. Return to `main`, fetch, and pull before your next task.

## Review checklist

- The change addresses one task and avoids unrelated edits.
- The build and relevant checks pass when applicable.
- Robot behavior changes include safe test steps and recorded conditions.
- Documentation and examples are updated where needed.
- No secrets, private student data, build output, or unrelated files are included.

## Keeping this fork current

A coach or designated maintainer should use GitHub's **Sync fork** control to bring upstream PedroPathing changes into `main`. Review release notes, SDK compatibility, and robot tests before adopting a version for competition. Syncing this library fork does not update the team's separate robot-code project automatically.

Keep team-specific OpModes, hardware-map names, autonomous routes, and match tuning in the robot-code repository.
