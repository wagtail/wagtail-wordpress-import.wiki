Create a new release and upload to PyPi

Clone [this repo](https://github.com/torchbox/wagtail-wordpress-import) and stay on the `main` branch

- Bump the version in [<package_name>/init.py](https://github.com/torchbox/wagtail-wordpress-import/blob/main/wagtail_wordpress_import/__init__.py) and commit it then push the change to the `main` branch.
- [Create a github release](https://github.com/torchbox/wagtail-wordpress-import/releases/new) (on the right hand side when you view the repository on the web)
- pip install --upgrade wheel setuptools twine (`wheel` is used to build wheelfiles. `setuptools` is Python's builtin tools for handling setup.py files, which can be updated with pip. `twine` is used to upload to pypi)
- run `python setup.py bdist_wheel`
- run `python setup.py sdist`
- Then cd into the `dist` folder the above commands will have created 
- run `twine upload <filename>` on both of the files (you will be asked for your PyPI login details here)
