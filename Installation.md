EBSDAM requires a patched MTEX version 3.3.2. The patch is attached!

If you have a previous version, unistall it first!

### Installation procedure:
1. Run Matlab with administrator rights.
2. Install MTEX 3.3.2 and patch it.
3. Rename or remove 'startup.m' script in MTEX root folder.
4. Extract EBSDAM to folder and change Matlab current folder on this folder.
5. Run 'startup_ebsdam.m' script.
6. Setup working directories. Run 'ui\setupWorkDirs.m'.
7. Run 'check_ebsdam.m' to check settings
8. Write loaders for your data and start to work.

### Uninstalation procedure:
1. Run Matlab with administrator rights.
2. Run startup_ebsdam('uninstall') at ebsdam root folder

### Reinstallation procedure:
1. Run Matlab with administrator rights.
2. Uninstall previous version at first.
2. Install new version.