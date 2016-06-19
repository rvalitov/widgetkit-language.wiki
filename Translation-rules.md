Below are general rules applied for translation of the Widgetkit and any plugins (widgets) for it, including custom widgets and plugins.

# General rules

## The % character
The words that are delimited by `%` character are used for dynamic substitution by actual values during run-time, and must be copied into the translated text "as is", for example, in the following string:

``
Posted in %categories%
`` 

all words must be translated except `%link%` which must be copied "as is" and placed in the correct position in the translated string. For example, for German language the translated string above will be:

``
Veröffentlicht in %categories%
``

## Special symbols
You are allowed to use HTML special characters using the standard HTML code names or code numbers, for example, `&copy;` is a name for the copyright symbol `©`. Read more about HTML symbols [here](http://www.w3schools.com/html/html_symbols.asp). 

If you meet special symbols during translation, then please handle them accordingly with care. Usually you will need just to copy such symbols and put them in appropriate position in translated text.

## HTML formatting tags
HTML tags can be used in translation to give a stress or styling to some words. Read more about formatting tags [here](http://www.w3schools.com/html/html_formatting.asp). Some examples:

| Original string  | The way it is rendered to the end user |
| ------------- | ------------- |
| `Color of text of the cluster marker. Example: <i>#ff0000</i>.`  | Color of text of the cluster marker. Example: _#ff0000_. |
| `Enables/disables the <strong>Scale control</strong> that provides a simple map scale.`  | Enables/disables the **Scale control** that provides a simple map scale.  |

When you encounter HTML formatting tags you should apply them accordingly to the translated string. Please, don't add HTML tags to your translation if the original text doesn't contain HTML tags.

## Testing
It's a common practice to test your translation by putting the resulting JSON file into the software that you translate. In this case you may actually test and verify how your translation looks and works.

# Transifex related rules
The rules below apply if you do the translation via the [Transifex service](https://www.transifex.com/). 

## When you finish translating
When you finish translating or updating translation and think that it can be included into the source code, please, [notify me](https://www.transifex.com/user/profile/Limarlav/) about this. I will include the translation in the next release of the software that you were translating.

## Translating multiple projects
If you translate multiple projects, then it's better (more efficient) to translate them sequentially, one by one, but not in parallel. Because the Transifex has a feature called TM ([Transition Memory](http://docs.transifex.com/setup/introduction-to-translation-memory/)) that allows to automatically translate text in new projects if such text has been already translated in other project. Usually at least 10% of every plugin or widget shares the same text, so, if you translate one project completely, then such translation may be used in other projects, too.

When a new translation language is added to a project, I automatically run the TM translation that will automatically translate phrases that have already been translated in other projects. Besides, such TM translation may be executed later. In this case, please, [contact me](https://www.transifex.com/user/profile/Limarlav/).

## Testing
The Transifex allows to download your translation as a JSON file that you can insert into the software that you translate, see the screenshot below:

![Widgetkit](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-language/images/download-json.jpeg)

In this case you may actually test and verify how your translation looks and works.