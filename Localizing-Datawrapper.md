This page documents how to translate Datawrapper to new languages, or fix existing translations.

In general, we need to differentiate between core localization and localization of visualization modules.

## Core localization

The core translations are stored in [/locale](https://github.com/datawrapper/datawrapper/tree/master/locale). We're using [gettext](http://www.gnu.org/software/gettext/), along with a [Twig extension](https://github.com/fabpot/Twig-extensions/blob/master/lib/Twig/Extensions/Extension/I18n.php) for translating frontend texts. 

Updating the master messages file:

```bash
❯ cd locale/
❯ ./update_messages.sh
```

To edit the .PO files of your locale we recommend to use an editor such as [poedit](http://www.poedit.net/).

## Localization of visualization modules
