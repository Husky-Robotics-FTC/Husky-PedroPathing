# Husky Robotics PedroPathing

This is the Husky Robotics FTC team's fork of [PedroPathing](https://github.com/Pedro-Pathing/PedroPathing), a path-following library for FTC robotics. It keeps the upstream history and gives the team a shared place to learn, review changes, and maintain team-specific work.

## Upstream resources

- Source: [Pedro-Pathing/PedroPathing](https://github.com/Pedro-Pathing/PedroPathing)
- Documentation: [pedropathing.com](https://pedropathing.com/)
- License: BSD 3-Clause; see [LICENSE](LICENSE).

## Team workflow

1. Start with an up-to-date `main` branch.
2. Create a branch for one task, such as `docs/tuning-notes` or `fix/pose-reset`.
3. Make focused commits with clear messages.
4. Open a pull request into this repository's `main`.
5. Ask a teammate or coach to review it; merge after review and checks.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/TEAM_WORKFLOW.md](docs/TEAM_WORKFLOW.md) for setup and team steps.

## Keeping the fork current

Use GitHub's **Sync fork** control to bring upstream changes into this fork's `main`. Review PedroPathing release notes and FTC SDK compatibility before adopting a version in a competition robot. Syncing this library fork does not automatically update the separate FTC robot-code project.

Keep robot-specific OpModes, hardware names, autonomous routes, and tuning values in the team's robot-code repository. Keep this repository focused on the PedroPathing library and reusable examples.

Do not commit passwords, access tokens, Wi-Fi credentials, private student information, or other secrets.
