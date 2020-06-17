 - Complete bugs and changes needed for the release 
 - `git flow release start [version number]
 - Ensure no stale references to current version, (find across project)
 - Update version number in `setup.py`

 - Make sure most recent versions of `setuptools` and `wheel` are installed:
`python3 -m pip install --user --upgrade setuptools wheel`

 - Make sure most recent version of `twine` is installed:
`python3 -m pip install --user --upgrade twine`

 - Upload the archives under `dist`:

python3 -m twine upload --repository django-address dist/*

 - User `__token__` as the user
 - Use private token as password

 - `git flow release finish [version number`
 - push to develop and master
 - draft and publish new release on github