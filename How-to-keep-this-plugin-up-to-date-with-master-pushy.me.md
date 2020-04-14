## Get Latest changes to keep this fork account up-to-date

1. Add remote upstream
``
git remote add upstream https://github.com/pushy-me/pushy-cordova
``

2. Fetch all the branches of that remote into remote-tracking branches

``
git fetch upstream
``

3. Make sure that you're on your master branch:

``
git checkout master
``

4. Rewrite your master branch so that any commits of yours that aren't already in upstream/master are replayed on top of that other branch:
``
git merge  upstream/master
``