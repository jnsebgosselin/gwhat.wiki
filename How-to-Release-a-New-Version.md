Welcome to the GWHAT wiki!

## Releasing a new version step-by-step instruction.

### Before publishing

Create a new PR named `PR: Release version x` and including the following TODO list:

- [ ]  Increase `version_info` and `__date__` in `__init__.py`
- [ ]  Increase `GWHAT_VERSION` in `appveyor.yml`
- [ ]  Increase release version in `conf.py` for documentation
- [ ]  Increase release version in `Splash.png` and `Splash.svg` using Inkscape
- [ ]  Increase release version in the `Banner`

### When publishing

- Run [build_gwhat_on_windows.bat](https://github.com/jnsebgosselin/gwhat/blob/master/releases/build_gwhat_on_windows.bat)
- Zip the distribution folder and publish it on GitHub.

### After publishing

- Increase `version_info` with 'dev' in `__init__.py` and push directly to master
- Build the new version on ReadTheDocs.
- Change the default version on ReadTheDocs.

