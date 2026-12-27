# Find the page: 400 questions about 104 open source projects

Each question has one job for a search tool: bring back the page of the project's own docs that answers it.
Use them for anything, against anyone, us included, and publish what you find.

- 400 questions, 104 projects, 16 programming languages (19 to 28 questions each), at most five a project.
- Every question comes with its right page or pages, a short answer, and the sentence of the page that proves it.
- Every project is fixed at one commit, so the answers stay checkable.
- The projects are ones that keep their docs in their GitHub repo.

## How they were made

1. **The projects were drawn by lot.** From GitHub's 200 most starred repos in each of 16 languages, shuffled with a
   fixed seed (20261226), the first seven that keep at least 12 fitting docs pages. Lists, books, courses, forks and
   archived repos stayed out, and so did the 40 projects of Firecrawl's public DevDex set, so the two can be used
   together.
2. **The pages were drawn by lot** with the same seed. Our own search had no part in it.
3. **Each question was written from one page alone**: what a developer would ask before knowing that the page exists.
   It names no title, file or address, and copies no four words in a row from the page. A script checked that.
4. **A second reading searched the whole docs of the project without knowing the page**, and came to the same page for
   466 of 491 questions. 31 questions were dropped: no clear answer, or several fair ones. Other pages that answer a
   question just as well were added as right pages.
5. **The first 400 that passed are the set**, taken in rounds so that every project and language is in it.
   No search tool, ours included, had seen a question when the set was closed.

## Scoring

Take the first ten different pages of one search. A page is right when it is one of the question's `pages` in that
repo, at any version, or the page of the same name on the project's own site.

- **first**: the first page is right
- **in 5**, **in 10**: a right page is among the first five, or ten

`answer` and `proof` are there to grade written answers too.

## Files

`questions.json`: `id`, `repo`, `commit`, `language`, `question`, `pages`, `answer`, `proof`

SHA-256: `f0ae837c18c0fab36e3ba2e2183d82298dab46e514d12d27b15b56bb02e470d6`
