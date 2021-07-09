![Workflow demo](https://user-images.githubusercontent.com/1744957/125079869-022e6300-e0bc-11eb-85f0-291a08a65507.png)

## Links

 - [Game.ci - Getting started](https://game.ci/docs/gitlab/getting-started)
 - [Github "Unity Actions" Project](https://github.com/game-ci/unity-actions)
 - [Github "Unity Reference" Project](https://github.com/webbertakken/unity-reference-project)
 - [The Game - 2D Roguelike](https://learn.unity.com/project/2d-roguelike-tutorial)

## Steps to set up Game CI workflow for a new game.

### Create a new game.

 - In the project root folder: `git init`
 - `git remote add origin git@github.com:yanniboi/game-ci-test.git`
 - Get a gitignore file from [gitignore.io](https://www.toptal.com/developers/gitignore/api/unity)
 - git add and commit and push
 - `mkdir .github/workflows`
 - `cp ../.github/workflows/template.yml .github/workflows/`
 - `cp ../.github/workflows/activation.yml .github/workflows/`
 - git add and commit and push


### Generate License
 - Open "Get Unity license activation file" workflow and run the workflow.
 - Download `Manual Activation File` artifact.
 - Extract zip.
 - Upload the file to [license generate](https://license.unity3d.com/manual)
 - Download `Unity_*.ulf` file


### Update CI Variables

 - Add a secret variable to your repo.
   - `UNITY_LICENSE` - The content of the file we just downloaded


### Customise your workflow to run tests.
 - Edit template.yml.
 - Add edit/play/all test jobs to you workflow.
 - git add and commit and push

### Customise your workflow to build games.
 - Edit template.yml.
 - Add jobs for your build targets to the workflow.
 - (optional) Make build jobs dependent on tests passing.
 - git add and commit and push
 - Download Standalone build and Android build to test.

### Customise your workflow to deploy games.
 - Edit template.yml.
 - Add a job for deploying to github pages.
 - Make deploy job dependent on the webgl build passing.
 - git add and commit and push
