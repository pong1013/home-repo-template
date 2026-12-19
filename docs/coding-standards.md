# Shared Coding Standards

These are suggested defaults. Adapt them to your projects and include only the
conventions that genuinely apply across repositories.

- Understand the relevant behavior before changing it. Reuse existing code
  and conventions when they fit the requirement.
- Make focused changes and preserve unrelated work.
- Update regression coverage and documentation when behavior changes.
- Run the relevant repository's verification commands before handing off.
  When a feature spans repositories, verify the affected integration as well.
- Report verification results and explain any checks that could not run.
- Follow each repository's Git, review and delivery policies.
- Keep credentials and local runtime state out of committed files.
