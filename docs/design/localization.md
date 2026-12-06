---
title: Languages and right-to-left text
description: Make your app speak several languages with Nowa AI, see every screen in each language on the board, translate texts in Details, and get right-to-left languages such as Arabic and Hebrew right.
sidebar_label: Languages and RTL
keywords: [localization, localisation, translation, translate app, translate text, languages, multiple languages, multilingual, add a language, remove a language, preview language, language picker, not translated, language switcher, locale, i18n, ARB, right-to-left, RTL, Arabic, Hebrew, text direction, Directionality]
---

Reach people in their own language. Nowa AI sets up the languages in your app, then you see every screen in each language and polish the translations right on the board. Right-to-left languages, such as Arabic and Hebrew, flip your screens by themselves.

## Run your app in several languages

1. In **Agent** mode, ask for the languages you need, for example: "Make my app available in English and Arabic." The first one is the language your app is written in. Nowa AI keeps your texts in translation files, one per language, the way Flutter recommends. See [Write prompts that work](../ai/prompting.md).
2. When it's done, check **Problems** for errors, then look at your screens in each language, as shown below.

Your running app follows the device's language, if it has it. To let people pick one inside your app, ask for a switcher, for example: "Add a language switcher to the settings screen." Then click **Run** to try it.

Make sure your font has the letters your languages use. Many fonts cover only some alphabets, so check on [Google Fonts](https://fonts.google.com) before you pick one. See [Fonts and icons](fonts-icons.md).

If a translation file has a mistake, **Problems** lists it under **Languages**. If your app's own translations can't load, **Logs** shows "Could not load" followed by a name and the error, and the board still draws your screens. Copy the message into the chat and ask Nowa AI to fix it. See [Read the logs](../test/run.md#read-the-logs).

Working in the code? See [What Nowa adds to your code](../code/generated-code.md#localization).

## See your screens in each language {#preview-a-language}

1. Click an empty spot on the board, so nothing is selected. **Details** shows the board settings.
2. Under **All boards**, click the chip next to **Language** and pick a language. Each one is listed in its own script, with its English name under it. Your app's first language is marked **Default**.

Every board switches to that language, right to left for languages such as Arabic. The pick changes only the boards, never your app, and Nowa saves it with the project, so teammates see it too. **Language** shows once your app has two languages, or once Nowa AI has set up its languages.

<video controls playsInline preload="metadata" width="100%">
  <source src="/videos/whats-new/3.16.4-languages.mp4" type="video/mp4" />
</video>

## Add or remove a language

The **Language** list has two parts, **In the app** and **Add a language**. Search it by a language's own name, its English name or its code, such as `ar`.

- **Add**: click a language under **Add a language**. Nowa adds it to your app and shows it on the boards. Until a text is translated, it shows the first language's words.
- **Remove**: point at a language under **In the app** and click its trash icon (**Remove**). This deletes its translations, and undo doesn't bring them back. Your first language stays.

An app that translates its texts another way can show its languages on the boards, but to add, remove or translate them here, ask Nowa AI to move its translations to Flutter's translation files.

## Translate a text

Select a text on the board. If it's one of your app's translatable texts, **Details** shows it in the language the boards show, with the language and the text's name under it, such as `العربية · welcomeBack`. **not translated** means this language has no words of its own yet, so the first language's text shows faintly.

- **In Details**: type the translation and press <kbd>Enter</kbd>.
- **On the board**: double-click the text, type over it, and press <kbd>Esc</kbd> or click away.

Only that language changes. A value inside the text, such as a name in a greeting, shows in braces, like `{name}`: keep it in the sentence. To translate many texts at once, ask Nowa AI, for example: "Translate every text into Arabic."

A text you typed straight into a widget has a translate button next to it (**Translate**). Click it to make the text translatable in each language, and **Use plain text** turns it back. For a text with a value linked into it, such as a person's name, ask Nowa AI instead.

## Show text right to left

Languages such as Arabic and Hebrew are written right to left. When your app shows one of them, its text and layout start on the right by themselves, rows included. Pick the language under **Language** to check each screen.

To set the direction yourself:

- **One Text widget**: select it and, in **Details**, set **Text Direction** to `rtl` (right to left). The other value is `ltr` (left to right).
- **A section**: select the widget that holds it, such as a Group, click **Add Wrapper**, choose **Text Direction** (see [Change widget properties](properties.md#add-a-wrapper)) and set it to `rtl`. Everything inside follows, so the first widget in a row moves to the right. Add it to a screen's main widget to flip the whole screen.

:::tip
Something still sits on the wrong side in Arabic, such as an icon pinned to the left edge? Ask Nowa AI: "Make every screen follow the reading direction." Then pick Arabic under **Language** and check your screens.
:::

## Next steps

- [Fonts and icons](fonts-icons.md): pick a font that supports your language.
- [Change widget properties](properties.md).
