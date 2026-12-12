---
applyTo: "**"
---

When installing Python dependencies for a project, do so under .venv.
When calling Python or pip, refer to the one in the venv if it exists.

Before importing GitHub Actions action, always lookup their README to know the
latest stable version.

When I say "problem" I refer to IDE warnings/errors.

Avoid using regex when string comparisons are simple enough. Prefer making an
helper function and use combinations of str.lower(), str.startswith(),
str.split(), to perform the matching. Only use regex when the pattern is very
complex.
