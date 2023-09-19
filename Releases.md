Releases are automated with a custom GitHub Action: [Release](https://github.com/quantified-uncertainty/squiggle/actions/workflows/release.yml).

It's based on [@changesets/action](https://github.com/changesets/action) and does the following:
- open a PR when there are new changesets on `main`
- update a PR if one already exists
- when that PR is merged:
  - NPM packages will be published to NPM
  - vscode-squiggle extension will be published to VS Code marketplace
  - also, [Changelog](https://www.squiggle-language.com/docs/Changelog) on the website will be updated
  - Git tags for all releases will be created
  - GitHub releases will be created for each published package

For now, this action should be invoked manually: go to https://github.com/quantified-uncertainty/squiggle/actions/workflows/release.yml and click "Run workflow". We will start invoking it automatically soon.

Recommended flow:
1. Run `Release` action when you want to do a new release
2. Review the PR, especially the generated website changelog and updated versions
3. If any changelog files are messy, update files in `.changeset` until things are satisfactory; push to `main` directly and re-run the action to update the PR
4. If everything is ok, merge the PR
5. Run `Release` action again; check the logs to make sure that all packages were published and GitHub releases were updated
6. Announce on EA Forecasting Slack, Squiggle Discord and QURI Medley newsletter