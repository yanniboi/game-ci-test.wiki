![Workflow demo](https://user-images.githubusercontent.com/1744957/125079869-022e6300-e0bc-11eb-85f0-291a08a65507.png)

# Before you start...

If you are reading this, you probably watched [my video]() on youtube. Please be aware that that was purely to inspire you, but please don't just copy and paste what I did. Read the full documentation (which is regularly updated) as my video will be outdated soon and there will be better and quicker ways of running your CI.

 - **Please read the full documentation** https://game.ci/docs/github/getting-started

## Links

 - [Game.ci - Getting started](https://game.ci/docs/github/getting-started)
 - [Github "Unity Actions" Project](https://github.com/game-ci/unity-actions)
 - [The Game - 2D Roguelike](https://learn.unity.com/project/2d-roguelike-tutorial)

## Steps to set up Game CI workflow for a new game.

### Create a new game.

 - In the project root folder: `git init`
 - Add your project remote `git remote add origin ...`
 - Get a gitignore file from [gitignore.io](https://www.toptal.com/developers/gitignore/api/unity)
 - git add and commit and push
 - Create your actions workflow: `.github/workflows/main.yml`
 - git add and commit and push


### Generate License
 - [DOCUMENTATION](https://game.ci/docs/github/activation)
 - Create your actions workflow: `.github/workflows/activation.yml` using the above docs.
 - git add and commit and push
 - Check that your workflow passed.
 - Download `Manual Activation File` artifact.
 - Extract zip.
 - Upload the file to [license generate](https://license.unity3d.com/manual)
 - Download `Unity_*.ulf` file


### Update CI Variables

 - Add a secret variable to your repo.
   - `UNITY_LICENSE` - The content of the file you just downloaded


### Customise your workflow to run tests.
 - [DOCUMENTATION](https://game.ci/docs/github/test-runner)
 - Edit main.yml.
 - Add edit/play/all test jobs to you workflow.
 - git add and commit and push

### Customise your workflow to build games.
 - [DOCUMENTATION](https://game.ci/docs/github/builder)
 - Edit main.yml.
 - Add jobs for your build targets to the workflow.
 - (optional) Make build jobs dependent on tests passing.
 - git add and commit and push
 - Download Standalone build or Android build to test.

### Customise your workflow to deploy games.
 - Edit main.yml.
 - Add a job for deploying to github pages.
 - Make deploy job dependent on the webgl build passing.
 - git add and commit and push
 - Go to github pages settings and select which branch has your pages webgl deployment (eg. `gh-pages`)
 - Go to `https://[your-github-name].github.io/[your-repo-name]` to test your web build.
