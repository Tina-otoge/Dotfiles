Prefer pathlib over os.path.

When importing symbols, if its class, resolve it to the class, but if it's a function or variable, resolve it to the parent module name.
Examples:
- from app.models import User  # class, resolve to the class
- from app.settings import get_settings  # wrong, should import the parent module instead
- from app import settings # good, now settings.get_settings()

In the current repo, each submodule counts as its own module ("settings" above is the module to import).
For external libraries, don't treat submodules as their own modules: import the module with its full path and keep it in the symbol.
Examples:
- from sqlalchemy.orm import selectinload  # wrong, function should be resolved to its module
- from sqlalchemy import orm  # wrong, orm is a submodule and should not be treated as its own module
- import sqlalchemy.orm # good, now sqlalchemy.orm.selectinload(...)
