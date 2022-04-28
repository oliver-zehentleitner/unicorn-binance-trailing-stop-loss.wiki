## URLs
Conda-Forge feedstock: https://github.com/conda-forge/unicorn-binance-trailing-stop-loss-feedstock

Alias module:
- https://github.com/LUCIT-Systems-and-Development/ubtsl
- https://github.com/conda-forge/ubtsl-feedstock

## Create and distribute releases
### Prerequisite
- Windows VM with pyinstaller and InnoSetup installed (linked to bin folder)

### Packageing
1. Update Version in Changelog, Sphinx config.py, InnoSetup setup-script-ubtsl-bot.iss and Manager
2. ./pypi/crate_wheel.sh
3. ./pypi/upload_wheel.sh
3. In Windows VM do `.\bot\create_win_exe.bat`
4. Create Github Release and upload files
