# New locale
To make a new locale for MKS WiFi Plugin you will need:
* Some linguist app (e.g. Poedit).

Steps:
. Create new directory with locale name in `i18n` directory of the plugin (e.g. ru_RU) (must be named as Cura ones);
. Open `mksplugin.pot` in linguist app and create a new translation file `mksplugin.po` in created locale directory;
. Translate everything you need in this translation;
. Commit new `mksplugin.po` and make a Pull Request. Translation will be made automatically.

# Improve translation
To improve existing locale for MKS WiFi Plugin you will need:
* Some linguist app (e.g. Poedit).

Steps:
. Open `mksplugin.po` of the locale needed to be improved;
. Correct everything you need;
. Save `mksplugin.po`;
. Commit new `mksplugin.po` and make a Pull Request. Translation will be made automatically.