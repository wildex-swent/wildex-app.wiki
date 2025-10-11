All code changes should go through a PR. This ensures changes are **reviewed, tested, and clear** before merging.

## Pull Request (PR) Guidelines
- Keep PRs **small and focused** on a single feature or bugfix.
- Include a descriptive title and detailed description:
  - Purpose of the change
  - Related issues (`Closes #42`) or (`Related to #42` if it still doesn't close it)
  - Trade-offs or known limitations (Optional, if available)
  - How to test
  - Additional Remarks (Optional)
- Include **unit/integration tests** where applicable.
- Draft PRs can be used for **early feedback** on work-in-progress.

### Examples PR
```markdown
## Description
This PR implements offline caching for animal sightings, allowing users to view their previously recorded sightings even without an internet connection. Data is cached locally on the device and synced automatically when the app reconnects.

## Related issues
Closes #57

## Trade-offs or known limitations 
- Currently, only the last 50 sightings are cached to avoid storage overflow.
- Images are compressed for storage, which slightly reduces quality.
- Offline rescue alerts are not available; notifications require internet.

## How to test
1. Open the app with internet connected and add a few new sightings.
2. Turn off Wi-Fi and mobile data.
3. Verify that previously added sightings are visible in the collection and map.
4. Reconnect to the internet and confirm that new sightings sync to Firebase automatically.
```

### Small PRs
- For **tiny changes** (e.g., fixing a typo, small refactor, or minor bug), you do **not need a full description**.
- A simple title describing the change is sufficient, e.g., `Fix typo in SightingList`.
- Include **related issues** if applicable, e.g., `Closes #101`.
- Include **tests** only if relevant.
- Add a short note on how to test if needed, e.g., `Open the sightings list and verify the text displays correctly`.
- Even for small PRs, maintain the **review workflow**: assign a reviewer, address comments, and ensure CI passes.

### Example Small PR
```markdown
- Consolidated repeated logic in `AnimalSightings` class into a single reusable method.
- No functional changes.

Closes #56
```
```markdown
- Corrected spelling of "descrition" to "description."

Closes #67
```
```markdown
- Tweaked sighting card layout for better visual hierarchy.
- Made "Add Sighting" button more prominent.

Related to #27
```

## Review Workflow
1. Assign a reviewer (at least one per PR).
2. Reviewer checks:
   - Correctness
   - Readability and maintainability
   - Code style and design patterns
   - Edge cases and error handling
3. Author must **address all comments** before merging.

### Good PR Review Examples
1. Constructive Feedback
```markdown
- The method `syncSightings` should handle network failures more gracefully. Consider adding a retry mechanism or error message for the user. Here's a possible solution: [code snippet].
```
2. No Major Changes Needed
```markdown
- Looks great overall! One small thing: can we ensure all strings use single quotes for consistency?
```

### Bad PR Review Examples
1. Vague Feedback
```markdown
- "This is wrong. Fix it."
```

2. Dismissive Tone
```markdown
- "Why did you even do this? We don’t need it."
```

