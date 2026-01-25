# Contribution Guide

This document outlines the branching strategy and GitHub workflow used for collaborating on this project.

---

## Branching Strategy
This project follows the **Feature Branch Workflow** (GitHub Flow style), where all work is done in short-lived branches created from `main` and merged back into `main` via Pull Requests.

Reference: https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow

Rules:
- **All branches are created from `main`**
- **All Pull Requests merge back into `main`**
- Sub-issues do **not** branch off other branches
- If a sub-issue depends on another, merge the dependency first.


## Branch Naming Convention

Branches **must** be named using the GitHub issue number followed by a kebab-case version of the issue title:

`<issue-number>-<issue-name>`

### Example

Issue: **Select Number of Tickets #14**  
Branch name: `14-select-number-of-tickets`

---

## Creating a Branch from an Issue (Recommended)

You can create branches directly from the GitHub issue page using the **Create a branch for this issue** button on an issue's page. This ensures:

- Correct branch naming
- Automatic linkage between the branch and the issue

<img width="365" height="160" alt="image" src="https://github.com/user-attachments/assets/83c8fb8e-b894-48b5-90bc-05cd221a20cd" />

---

## Handling Issue Dependencies

If an issue depends on another issue, clearly state this in the issue description.

e.g. `Depends on #<issue-number>`

GitHub will automatically convert this into a clickable link.

<img width="976" height="322" alt="image" src="https://github.com/user-attachments/assets/647868aa-5034-4fe6-8b20-38f937e979fb" />

---

## Breaking Down Large Issues into Sub-Issues

Large issues should be split into smaller sub-issues. Each sub-issue that involves development work must be completed in its own branch.

<img width="978" height="627" alt="image" src="https://github.com/user-attachments/assets/8a3261ca-7fad-45f9-9583-55c322aefa58" />

The parent issue acts as a **tracking issue** (no branch is created for it). This keeps work small, reviewable, and easier to merge.

---

## Keeping Your Branch Up to Date

To reduce merge conflicts, regularly sync your branch with `main`.

### Recommended steps

    git checkout main
    git pull origin main
    git checkout <your-branch>
    git merge main

Do this frequently, especially before opening or updating a PR.

---

## Pull Request (PR) Guide

### Open a Draft PR Early

As soon as you start working on a branch, open a **Draft Pull Request**.

<img width="1024" height="589" alt="image" src="https://github.com/user-attachments/assets/1c7a5b40-fd55-4b6d-8504-9601a86b2424" />


Benefits:
- Team visibility
- Early CI feedback
- Early detection of merge conflicts

### Link Your PR to the Issue

After opening a PR, you **must** link it to the related issue using **one** of these methods:

**Option 1 — PR Sidebar (Manual Linking)**  
https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#manually-linking-a-pull-request-to-an-issue-using-the-pull-request-sidebar

**Option 2 — Keyword in PR Description**

Add this line to your PR description:

`Closes #<issue-number>`

This ensures the issue is automatically tracked and closed when the PR is merged.
