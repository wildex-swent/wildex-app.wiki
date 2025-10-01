All code changes should go through a PR. This ensures changes are **reviewed, tested, and clear** before merging.

## Pull Request (PR) Guidelines
- Keep PRs **small and focused** on a single feature or bugfix.
- Include a descriptive title and detailed description:
  - Purpose of the change
  - Related issues (`Closes #42`)
  - Trade-offs or known limitations
  - How to test
- Include **unit/integration tests** where applicable.
- Draft PRs can be used for **early feedback** on work-in-progress.

### Example PR
```markdown
# Title:
Add offline caching for animal sightings

# Description:
## Purpose of the change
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

## Review Workflow
1. Assign a reviewer (at least one per PR).
2. Reviewer checks:
   - Correctness
   - Readability and maintainability
   - Code style and design patterns
   - Edge cases and error handling
3. Comment clearly using prefixes:
   - `Important`: critical issue
   - `Question`: clarifications needed
   - `Nitpick`: minor improvement
4. Author must **address all comments** before merging.
