# Update this wiki

The wiki must match the code. Update it in the same change as the code.

## When

Update the wiki when a change:

- adds, removes or renames a resource method or an endpoint key in `src/api/endpoints.ts`;
- changes an input field, a result field, a request path or a method;
- finds new OpenBoxes behavior (add it to [Known OpenBoxes issues](Known-OpenBoxes-issues)).

The project rule is `.est_ai/rules/project/endpoint-wiki.md` in the ob-api repo.

## How

1. Clone the wiki: `git clone https://github.com/EyeSeeTea/ob-api.wiki.git`.
2. Edit the page of the resource, and the task table on [Home](Home) if a task changed.
3. Commit with a Conventional Commits title, for example `docs(wiki): add stock transfer rollback`.
4. Push after the code PR is merged, or say in the PR that the wiki is ready to push.

## Page format

- 1 page for each group of resources. Each page has: Methods (method, request, result), Inputs, an example, Notes.
- Write in Simplified Technical English: short sentences, active voice, one instruction for each step.
- Do not add dates, branch names or PR numbers: git history records them.
- Use the OpenBoxes names. Write `nothing` for a method that resolves with `undefined`.
