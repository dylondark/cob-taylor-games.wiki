The QMake file (cob-taylor-games.pro) specifies how the project should be built, and serves as the project file when opening in Qt Creator.
- Any folders that house files used in the QMake file should be listed in `INCLUDEPATH` (for example: `./include`).
- Code files in HEADERS and SOURCES should not have path prefixes since they are already listed in `INCLUDEPATH` (for example: `include/bgwidget.h \` should just be `bgwidget.h \`).
  - **Qt Creator will automatically add these path prefixes when creating code files, so make sure to remove them!**
- Files in `HEADERS` and `SOURCES` should go on separates lines.
- For functions, only closing curly bracket on separate line (K&R style).