Welcome to the python-ags4 wiki!

This project is built in Ubuntu 20.04 and packaged using `poetry` (python-poetry.org). Unit testing is done using `pytest`.

- Instructions on how to install `poetry` can be found at https://python-poetry.org/docs/.
- This package does not come with _setup.py_ and _requirements.txt files_. Instead, all dependency information is provided in the _pyproject.toml_ and _poetry.lock_ files.
- A development environment can be setup by running `poetry install` from within the root directory of the git repo. It will install all packages listed in the _poetry.lock_ file and also install `python_ags4` in editable mode.
  (Running `pip install -e` to install the package in editable mode does not work because there is no _setup.py_ file.)
- If you want only the dependencies installed, then run `poetry install --no-root` instead.
- Unit tests can be run by running `python -m pytest` from within the root directory of the git repo.

Dev directory structure:

<img src="https://github.com/asitha-sena/python-ags4/blob/master/docs/media/dev_directory_structure.png" width=250>