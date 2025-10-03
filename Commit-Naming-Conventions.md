
1. **Be Clear & Descriptive**: Explain *what* and *why*.
2. **Use Imperative Mood**: E.g., "Fix bug" not "Fixed bug."
3. **Short Subject Line**: Max 50 characters. Use a detailed body if needed.
4. **Capitalize Subject**: For readability.
5. **Reference Issues**: Link commits to issues (optional).

---

### Conventional Commit Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

* **type**: `feat`, `fix`, `docs`, `chore`, etc.
* **scope**: Optional (e.g., `api`, `auth`).
* **description**: A brief summary of the change.
* **body**: Detailed explanation (optional).

  * **Wrap lines at 72 characters**: Each line should be no longer than 72 characters.
* **footer**: Reference issues or breaking changes (optional).

---

### Example Commit Messages

1. **Short Commit (subject only)**:

   ```
   feat(api): add user registration endpoint
   ```

2. **Commit with Body**:

   ```
   fix(auth): resolve password reset issue

   Fixed an issue where users were unable to reset their passwords
   due to incorrect token validation. Now users can reset their
   passwords as expected.

   Closes #56
   ```
**Note:** If a commit is related to an issue but doesn't close it, use _"Related to #<issue_number>"_ in the footer.
