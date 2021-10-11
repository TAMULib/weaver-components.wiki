* Ensure sprint branch has all the checks passing.
* Update ChangeLog.md file.
* Ensure proper version in `./package.json` and `./projects/wvr-elements/package.json`.
* Merge sprint into master branch.
* Close all issues from the sprint and archive the closed issues on the project board.
* Ensure version is correct in both `package.json` and `projects/wvr-elements/package.json` (push a version update directly to the staging branch if necessary)
* Cut new release from master branch on Github.
* Ensure the DOCKER_SERVER variable is set using `npm config set` command. Sometimes this doesn't work and you'll need to set this manually in `./package.json` The value should be everything up-to but not including the colon.
* Run `npm run build:docker`.
* Run `npm run publish:docker`.
* Make sure you're logged in to npm and have write access to the repo. `npm login`
* Run `npm run publish:npm`.
* Request deployment of the new docker tag from application deployment.


