### Feature-freeze

Once a release due date has been established, the feature-freeze date should be communicated to all developers. Usually about 1 week prior to release.

### Authors and contributors

freud code contributions are recorded in the documentation "Credits."

### Notes
`bumpversion` is configured to _not_ make a tag. GitHub's release tool will make the tag when you click "Publish Release."

### Checklist

* [ ] Create release branch (see instructions below).
* [ ] Finalize changelog entries (review recent commits and pull requests to ensure completeness).
  - The changelog headers are `Added`, `Fixed`, `Changed`, `Deprecated`, and `Removed` (in that order).
* [ ] Update version and release date in changelog.
* [ ] Update git submodules in the `extern` directory.
* [ ] Make sure that package requirements are consistent in `setup.py` and `requirements.txt`.
* [ ] Reformat C++ with clang-format: `clang-format -style=file -i cpp/**/*`
* [ ] Update the contributors with `git shortlog -sne > contributors.txt`
  - If any contributors are duplicated or misnamed, edit the `.mailmap` file.
* [ ] Bump version with `bumpversion [patch|minor|major]` command.
* [ ] Push release branch (but don't push tags yet!).
* [ ] Create a pull request for the release branch.
* [ ] Check [TestPyPI](https://test.pypi.org/project/freud-analysis/) package builds and review README.
* [ ] Push tags with `git push origin master --tags`
* [ ] Merge the release branch's pull request into `master`.
* [ ] Update the [freud tarball archive](http://glotzerlab.engin.umich.edu/Downloads/freud/) using the private `tarball-generator` tool (requires private repository access and AFS webserver access).
* [ ] Update [conda-forge feedstock](https://github.com/conda-forge/freud-feedstock/). A pull request will be automatically created by the conda-forge autotick bot within a few hours. **However, the recipe must be manually updated if dependencies have changed since the last release.**
* [ ] Verify that ReadTheDocs, PyPI, and conda-forge have been updated.
  - conda-forge may take 1 hour or so after the PR is merged for the CDN to update).
* [ ] Notify the Glotzer group via Slack and post the changelog on the [freud-users](https://groups.google.com/forum/#!forum/freud-users) Google Group.

### Create release branch
```
git fetch origin
git checkout master
git pull
git checkout -b release/X.X.X
git push -u origin release/X.X.X
```

### Merge release branch
```
git checkout release/X.X.X
git pull
git checkout master
git pull
git merge --no-ff release/X.X.X
git push
git branch -d release/X.X.X
```