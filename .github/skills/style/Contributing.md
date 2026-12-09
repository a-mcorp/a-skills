<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->
# Contributing Conventions

## Repositories
- The 'Maintainer' is the owner of the repository. These conventions apply to every Contributor, the Maintainer included.
- Follow the existing layout, naming and comment style of the repository.
- Base a new repository on an existing template where one fits its use case, and include only the tools it needs.
- Keep templates lean: define the form of a project - the files, the folders, their purpose and placeholders - not the methods for filling it in. Give the tools in a template as placeholders, with an example in a comment.
- New tools and dependencies require the Maintainer's approval, usually in the Pull Request. Name each one and the reason for it in the description.
- Do not edit generated files by hand (marked as generated in their header or the `README.md`). Change their source files and run the tool instead. Report a value that is evidently wrong in the Pull Request.
- Never commit third-party documents (datasheets, drawings, manuals, saved documentation pages). Link them instead.

## Commits and Branches
- Do not use Conventional Commits prefixes (e.g. 'feat:', 'chore:', 'docs:'). Write plain, descriptive commit messages.
- Commit changes on a `feature/<acronym>` branch, then open a Pull Request from the repository's template, with a descriptive title and the new `CHANGELOG.md` entries copied into its description.
- Leave committing and pushing to the Operator, who takes responsibility for the changes.
- Follow the branching strategy of the repository:
  - Trunk-based: `trunk` is the only long-lived branch; feature branches reach it through Pull Requests, squashed on merge.
  - Gitflow: feature branches reach `develop` through Pull Requests, squashed on merge; `develop` reaches `main` through a Pull Request with a merge commit.
- Use the trunk-based strategy by default, and Gitflow for projects with regular collaborators.
- Changes reach the long-lived branches (`trunk`, `develop`, `main`) only through Pull Requests; never commit, merge or force push into them directly.

## Pull Requests
- When filling in a Pull Request template, keep all of its comments (`<!-- ... -->`) and write each section's content below its comment. Copy the new `CHANGELOG.md` entries into the Changelog section.
- Treat a Pull Request into the trunk (`main`, `trunk`) as a release. Title it by the repository's own pattern, read from its earlier release Pull Requests or merge commits: either the version first ("<version> - <description>") or "Release <version>", optionally followed by ": <description>".
- Open the Changelog section of a release with the story line "Release <version>:". The version appears only there and in the title; the Summary and Comments may name the level (major, minor or patch) instead.
- Give a Pull Request into `develop` a descriptive title with no "Release" and no version, as it is not a release.
- A release train - repositories that depend on each other, released together - keeps one Pull Request per repository, each with its own title and its own `CHANGELOG.md`, which lists only that repository's changes. When they are released at the same time, they share one version and one tag, set by the highest level of change among them and higher than each repository's latest tag. Each Summary names the other repositories of the train, and they are merged and deployed in the order of their dependencies.
- The Summary is a short description of the work as a whole, in prose, not a list; the Changelog section lists every change. Fill in Examples (screenshots of new features, or anything worth showing) and Testing where they apply, at the Operator's discretion; otherwise, leave them with only their comment.
- Limit a Pull Request description to the changes. Do not tell the Maintainer or other Contributors what to do next (e.g. tagging or merging), as those steps depend on each repository's workflow.
- Tick the "An assistant helped to write these changes" checkbox in the Pull Request template when an assistant helped to write the changes; without such a checkbox, state it in the description.

## Licences and Personal Data
- Never put personal names or other personal data in code or comments; authorship is recorded in git and in the Pull Requests, where it can be found and removed on request (GDPR). Copyright lines, licence notices and the attributions they require are exempt.
- In a repository being contributed to, never change the `LICENSE` or `NOTICE` files, the copyright lines or the existing attributions (file headers, credits, maker's marks). New files take the repository's licence.
- In a new project created from a template, choose its own licence only where the template's licence allows it, and keep the attributions that licence requires.
