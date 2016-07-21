## All Releases

### Pre-Release

* Update `VERSION` in settings.py to reflect the number of the new release
* Submit a PR to merge `develop` into `master`
* Merge PR once CI has finished successfully
* Create a new release with a brief changelog
  * Create a new tag for the version number in the format `vX.Y.Z`
  * Name the release in the format `vX.Y.Z - YYYY-MM-DD`

### Post-Release

* Update `VERSION` in settings.py to reflect the upcoming release (e.g. `1.2.3-dev`)

## Minor Version Bumps

### Pre-Release

* Update `requirements.txt` as appropriate
* Perform a new install of the `develop` branch following [the current documentation](http://netbox.readthedocs.io/en/latest/)
