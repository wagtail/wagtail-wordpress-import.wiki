Create a new release and upload to PyPi

- Bump the version in [<package_name>/init.py](https://github.com/torchbox/wagtail-wordpress-import/blob/main/wagtail_wordpress_import/__init__.py) and commit it.
- Create a github release (on the right hand side when you view the repository on the web)
- pip install --upgrade wheel setuptools twine ('whee'l is used to build wheelfiles. 'setuptools' is Python's builtin tools for handling setup.py files, which can be updated with pip. twine is used to upload to pypi)
- python setup.py bdist_wheel
- python setup.py sdist
- Then cd into the dist folder the above commands should've created and run twine upload <filename> on both of the files (you will be asked for your PyPI login details here)
- Log in to pypi and add "torchbox" and any other developers who may need to make releases in the future as maintainers on the package
