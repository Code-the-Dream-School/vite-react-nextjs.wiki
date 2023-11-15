# Course Technical Details

## Course Technical Details

### Composition and Access

- one private repo for course materials
	- all materials maintained on `main`
		- pr's submitted for each change
		- maintainers approve and merge PRs
	- permissions for staff, instructors, reviewers, cils: read, open issues, submit PRs
	- permissions for maintainers: merge, ticket management
- one public repo per lesson example app
	- permissions for maintainers: merge, ticket management
	- branched-based deployments of apps
- one private repo per code-along app
	- permissions for instructors, reviewers, cils: read, open issues, submit PRs
	- permissions for staff, curriculum maintainers: merge, ticket management
- lecture example code app will be available on a public repo
	- each lesson will be a branch
	- each branch will have a corresponding deploy
- code-along app will be on a private repo, accessible to staff and volunteer maintainers
	- each lesson will have a corresponding deploy
	- try to slip in a modal that will encourage students to use the browser developer tools and the React dev extension

### Branching Strategy for Course Materials

- complete course materials kept on main
- create working branch to fix or update
	- suggested naming convention `<<update_type>>/<<terse-description-slug>>`
		- types can include: update, fix, enhancement, editorial, or other similar single-word that provides context as to *why* an update is proposed
		- description slug should be very short but hint at the specific change made.
	- open PR against main
	- add details about the proposed change in merge request
	- link to any ticket in merge request description
- repo maintainer reviews any changes then merges approved changes and updates related issue tickets.

### Branching Strategy for Lesson Example and Code-Along Apps

- each lesson is a fork of its predecessor
- branch naming structure: `part<<(01|02)>>_lesson<<(0|1)[0-9]>>-<<terse-title-slug>>` Eg: `part01_lesson03-components`
- include all of the code created up to and including completion that week's lesson
- fixes and enhancements are addressed at the lesson where they first appear in the codebase. Once approved, repo maintainer has to propagate changes through all proceeding lesson branches then update any issue tickets.
- `main` serves as a source of truth for artifacts that exist, unmodified, across all lessons.
	- All contents must remain identical across all branches - changes to `main` have to be propagated across all lesson branches
	- Used to maintain any files and directories that persist, unmodified, across all lesson branches.
		- freshly installed instance of [Vite's React template](https://github.com/vitejs/vite/tree/main/packages/create-vite)
		- custom README.md for the project
			- app synopsis
			- instructions on repo's usage
			- links to live sites for each lesson
			- instructions on how to to use browser dev tools and extensions
		- include a footer to display weekly lesson metadata
			- display week, part, and lesson number
			- link to CTD Learns App page
			- link back to branch
			- links to instruction on how to use dev tools and React Dev Tools extension (Chrome + FF. Not available on Safari)

Example graph:

```mermaid
gitGraph
	commit id: "start"
	commit id: "installed React"
	branch part01_lesson01-setup
	checkout part01_lesson01-setup
	commit id: "lesson 1 completed"
	branch part01_lesson02-intro
	checkout part01_lesson02-intro
	commit id: "lesson 2 completed"
	branch part01_lesson03-components
	checkout part01_lesson03-components
	commit id: "lesson 3 completed"
	checkout main
	branch fix/main/add-instructions
	commit id: "readme updated"
	checkout main
	merge fix/main/add-instructions
	commit id: "1- inclue updated readme"
	checkout part01_lesson01-setup
	merge main
	commit id: "2- inclue updated readme"
	checkout part01_lesson02-intro
	merge part01_lesson01-setup
	commit id: "3- inclue updated readme"
	checkout part01_lesson03-components
	merge part01_lesson02-intro
	commit id: "4- inclue updated readme"
	checkout part01_lesson01-setup
	branch fix/part01_lesson01-setup/issue-description
	commit id: "lesson one fix"
	checkout part01_lesson01-setup
	merge fix/part01_lesson01-setup/issue-description
	commit id: "include fix for lesson 1"
	checkout part01_lesson02-intro
	merge part01_lesson01-setup
	commit id: "2- include fix for lesson 1"
	checkout part01_lesson03-components
	merge part01_lesson02-intro
	commit id: "3- include fix for lesson 1"
```

### Deployment

#### Course Materials

#### Each Lesson Example App

#### Each Lesson Code-Along App
