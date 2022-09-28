# Release a new version

In order to release a new version of IONOSCTL, a new tag will be created.
- [ ] from the terminal, make sure you have the `master` branch up to date. Use `git pull`
- [ ] _note_: it is recommended to update the `docs/CHANGELOG.md` file with the new version and merge it (optional step if the documentation is already updated)
- [ ] it is recommended to use the following commit message when updating `docs/CAHNGELOG.md` file: "doc: update version MAJOR.MINOR.PATCH" to be able to track the commit history and see when the release was created and what has been changed since
- [ ] from the terminal, create a new tag using `git tag` command. (e.g.: `git tag -a "vMAJOR.MINOR.PATCH" -m "IONOS Cloud CLI version MAJOR.MINOR.PATCH"`
- [ ] push the new tag and a CD workflow will be triggered - will result in new a release [here](https://github.com/ionos-cloud/ionosctl/releases): `git push origin (tag-here)`
- [ ] after the new release is created, update the corresponding release notes
- [ ] Release on snap by running `snapcraft` then `snapcraft upload --release=stable ionosctl_(tag-here)_amd64.snap`

Done with the release of a new version of the IONOSCTL. 🎉