# Husky Robotics Git workflow

## Branches and pull requests

- `main` is the shared version that teammates review.
- Start each task on a new branch created from an up-to-date `main`.
- Keep one task per branch; use names such as `docs/alignment-notes`, `fix/pose-reset`, or `experiment/path-visualizer`.
- Commit small, clear changes and push the branch.
- Open a pull request into `main`, explain the change and how it was checked, and request a teammate or coach review.
- After approval, merge the pull request. Return to `main`, fetch, and pull before starting the next task.

## If a conflict appears

Pause and ask a teammate or coach to review the conflict before choosing which lines to keep. Do not discard another student's work to make the conflict disappear.

## Syncing with PedroPathing

A coach or designated maintainer should use GitHub's **Sync fork** control to bring upstream changes into this fork's `main`. Review release notes and SDK compatibility before adopting a new version in a competition robot. Syncing this source fork does not automatically update the FTC robot-code project.

## Data and robot safety

Never commit credentials, private student data, Wi-Fi passwords, or access tokens. Avoid generated build files. Record test conditions for robot behavior changes, and stop testing if the robot moves unexpectedly.
