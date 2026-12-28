Localized Text
==============

The ``LocalizedText`` data type is used to store text that needs to be displayed in multiple languages. Unlike the :doc:`Text <text>` data type, the LocalizedText data type allows the storage of the same text in multiple languages. It supports the whole range of UTF symbols, just like the :doc:`Text <text>` data type. The ``LocalizedText`` data type is essential for games that require localization support, and it makes it easy for game developers to manage text that needs to be displayed in multiple languages.

Source Code Type
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | Language                                              | Type                                                            |
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | C#                                                    | LocalizedText or System.String                                  |
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | TypeScript                                            | LocalizedText or string                                         |
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | C++ (Unreal Engine)                                   | FLocalizedText or FText                                         |
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | Haxe                                                  | LocalizedText or String                                         |
   +-------------------------------------------------------+-----------------------------------------------------------------+
Uniqueness
   Localized Text cannot be marked as unique.
Size
   May be limited in number of characters. 0 - no limit.
   
Example
-------

The value is stored as an object keyed by language tag:

.. code-block:: js

  {"en-US": "Hello", "fr-FR": "Bonjour"}

How Languages Work
------------------

- The languages of a project are declared once, in **Settings** → **Internationalization**: one **Primary Language**
  that content is authored in, and any number of **Translation Languages**. See
  :doc:`Internationalization <../../../advanced/internationalization>`.
- Language values are `BCP 47 <https://en.wikipedia.org/wiki/IETF_language_tag>`_ tags such as ``en-US`` or ``fr``.
- Adding a language creates no text. It adds an empty slot for that language to every Localized Text property.
- When game data is merged by an import or a patch, texts are merged **per language**: a language missing from the
  incoming value keeps its existing text. See :doc:`Document Merge Logic <../../../advanced/merge_logic>`.
- Translations are exchanged with translators as XLIFF, spreadsheet, or JSON files and imported back; see
  :doc:`DATA I18N EXPORT <../../../advanced/commands/data_i18n_export>` and
  :doc:`DATA I18N IMPORT <../../../advanced/commands/data_i18n_import>` for the command line.

When to Use It
--------------

Use ``LocalizedText`` for everything a player reads: names, descriptions, dialogue lines. Use
:doc:`Text <text>` for ids, system names, and asset paths, which must be identical in every language.

See also
--------

- :doc:`Data Types <../list>`
- :doc:`Text <text>`
- :doc:`Internationalization <../../../advanced/internationalization>`
- :doc:`Document Merge Logic <../../../advanced/merge_logic>`
