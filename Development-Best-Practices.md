# Development Flow

This page describes the basic development workflow for contributing to the project.

## 1. Create an Issue for All Work

All new work should start with an issue, including:

- Bug reports
- New features
- Improvements
- Planned maintenance work

## 2. Project Board Workflow

When an issue is assigned, it will automatically be added to the project board:

[Ridesheet Future Releases](https://github.com/orgs/full-path/projects/3)

Use the project board status to communicate the state of work:

- **Ready** — The issue has been discussed, approved, and is planned for development. Items in Ready should be actionable and have enough context to begin work.
- **In Progress** — The issue is actively being worked on.
- **Done** — The work is complete.

The project automation will:
- Automatically move issues to **Done** when they are closed.
- Automatically close issues moved to **Done**.
- Archive closed issues from the project board after 8 weeks.

## 3. Create a Feature Branch

Create one new branch per issue.

Branch names should clearly identify the issue or feature being worked on. Avoid combining multiple unrelated issues into a single branch.

## 4. Development Guidelines

Follow the contributor development guidelines:

https://docs.ridesheet.org/technical-guide/updating-the-code/

Also follow the versioning policy described in the project README.

## 5. Pull Requests

Open a pull request for any code that is ready to merge into `main`.

This applies even when:
- The change is small
- No review is required
- You are merging your own approved work

Pull requests provide a record of changes and connect completed work back to the issue.

## 6. Releases and Main Branch

Code in `main` may include changes that have not been released yet.

Changes in `main` may be approved for the next release but are not necessarily part of the current public release.

The **RideSheet Public Sample** should always match the latest released version number, not the latest commit on `main`.

Only update the public sample when a release is cut.

## Summary

The expected flow is:

1. Create an issue
2. Assign the issue (it is added to the project automatically)
3. Move it to **Ready** after discussion and approval
4. Create a dedicated feature branch for the issue
5. Move the issue to **In Progress**
6. Develop and test the change
7. Open a PR into `main`
8. Merge when ready
9. Close the issue