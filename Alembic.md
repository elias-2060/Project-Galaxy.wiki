# Working with Alembic
## Updating the database
If you added of removed something from the tables in the database classes, you can simply run
```python
alembic revision --autogenerate -m "description of what you did"
```
This will create a new version in the `alembic/versions/` directory. In this file is an `upgrade()` and a `downgrade()` function. In `upgrade()` are the changes you made to the tables in SQLAlechmy command format, in `downgrade()` you can find the changes that can be made to go back to before the changes that were made.

Now that a version file is created, you can do:
```python
alembic upgrade head
```
This will call the automatically generated `upgrade()` function from the version file you just created. This will update all tables that are currently in you database to match the new format. All existing items in the database will also be changed to match the new table format.

## Going back to a previous version of the database
If you want to do this run:
```python
alembic downgrade -1
```
This will downgrade the current version of the database by 1 version (from the Alembic version folder).

## Merging multiple changes:
After a merge, you can have multiple different heads. You can merge these with this command:
```python
alembic merge heads
```

## Creating a merge hook:
If you want to automatically make the merge when you merge branches, you can make a hook:
You make a file in `.git/hooks` called `post-merge` (no extention). In this file you write the following:
```bash
#!/bin/bash

# Define the Python code to execute
PYTHON_CODE=$(cat <<END
import subprocess

# Define your Alembic command
alembic_command = "alembic merge heads"

# Execute the command
subprocess.run(alembic_command, shell=True)
END
)
```
This will automatically merge the heads when you merge branches.


