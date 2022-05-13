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
2. [Create docs](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-suite/wiki/How-to-create-docs%3F)
3. ./pypi/create_wheel.sh
4. ./pypi/upload_wheel.sh
5. In Windows VM do `.\bot\create_win_exe.bat` (EDIT VERSION!) and then `"c:\Program Files (x86)\Inno Setup 6\ISCC.exe" "bot\InnoSetup\setup-script-ubtsl-bot.iss"` and then `.\bot\code_signing_win.bat`
6. Create Github Release and upload files
7. Edit discussion title (add version)
