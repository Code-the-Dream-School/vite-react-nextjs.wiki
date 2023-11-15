# Course Development and Maintenance

## Course Materials Composition and Access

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

## Branching Strategy for Lesson Example and Code-Along Apps

- each lesson is a fork of its predecessor
- branch naming structure: `part<<(01|02)>>_lesson<<(0|1)[0-9]>>-<<terse-title-slug>>` Eg: `part01_lesson03-components`
- include all of the code created up to and including completion that week's lesson
- errata are addressed at the lesson where they first appear in the codebase. Each correction has to be propagated through all proceeding lesson branches.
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

## Deployment (TBD)

### Course Materials

### Each Lesson Example App

### Each Lesson Code-Along App
