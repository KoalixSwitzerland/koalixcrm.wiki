Precondition:
Setup a .pypirc in the home folder of the developer
that includes the password and the username to access the pypi repo koalix-crm

A release includes the following steps:
1. Update setup.py with the new versions and dependencies
2. Update the requirements.txt documents within requirements folder add the new dependencies
3. Update LICENSE file with latest date
4. Update documentation explaining the new features
5. Update dashboard.py (add the new version to the dashboard visible for the user)
6. Commit changes 
7. Set a tag on the master
8. run command `python setup.py sdist upload -r pypi`
