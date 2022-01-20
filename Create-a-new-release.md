Create a new release and upload to PyPi

Clone [this repo](https://github.com/torchbox/wagtail-wordpress-import)
`cd wagtail-wordpress-import` (stay on the `main` branch)
- Bump the version in [<package_name>/init.py](https://github.com/torchbox/wagtail-wordpress-import/blob/main/wagtail_wordpress_import/__init__.py) and commit it. Then push to the main branch.

GitHub Web:

- [Create a github release](https://github.com/torchbox/wagtail-wordpress-import/releases/new) (on the right hand side when you view the repository on the web)

Locally: (to create the package files)

- run `pip install --upgrade wheel setuptools twine`
- run `python setup.py bdist_wheel`
- run `python setup.py sdist`
- Then cd into the `dist` folder the above commands will have created 
- run `twine upload <filename>` on both of the files (you will be asked for your PyPI login details here)

