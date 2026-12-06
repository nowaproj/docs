---
title: Create and edit themes
description: Set your app's colors, text styles and the look of its buttons, fields and other widgets in the Themes panel, so one change restyles every screen.
sidebar_label: Themes
keywords: [theme, themes panel, colors, color scheme, color roles, primary color, typography, text styles, dark mode, dark theme, light theme, seed color, scheme variant, brand colors, theme extension, Create Theme Setup, set as default, colors from, ThemeData]
---

A theme is your app's style guide: its colors, its text styles and the look of its buttons, fields and other widgets, all in one place. Change a color once in the **Themes** panel and every widget that uses it follows, right there on the board. Rebranding becomes one edit instead of a hunt through every screen.

It pays to set your theme early, before you design many screens. [Set the theme first](../guides/design-tips.md#set-the-theme-first) explains why.

## Open the Themes panel

1. Click **Themes** in the left sidebar, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>3</kbd>. The panel lists your themes, and the theme your app uses opens for editing below the list, with **Colors**, **Typography** and **Widgets**.
2. Once you pick a theme, the list folds to it, so the editor has more room. To see all your themes again, click the arrow next to the theme's name (**Show all themes**).

New projects start with two themes: `lightTheme` for a light look and `darkTheme` for a dark one. The board shows your app in the **Active** one, so you see every edit as you make it.

A theme written right in your app's main file, as in many imported projects, shows as **App theme** (and **App dark theme**). **Set in code** marks a value the panel can't change: ask Nowa AI to change it.

If the board doesn't seem to show a change, click **Refresh** to redraw your app with the current theme. While the panel has focus, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> and <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Y</kbd> undo and redo your theme edits.

**Open in New Tab** opens your themes as code. Working in the code? See [What Nowa adds to your code](../code/generated-code.md#themes).

![The Themes panel with lightTheme active: the header with the Refresh and Open in New Tab buttons, the theme list (lightTheme with its Active label, darkTheme, Create New Theme), the Colors tiles (Primary, Secondary, Tertiary and Surface, highlighted), Add color, the Brightness (Light, Dark) and Mode (Fixed, Seed) switches, and the start of Typography with the Default Font button (Roboto).](/img/docs/design/design-themes-1.png)

## Create a theme

Add a theme when you want a second look for your app, such as a high-contrast version or a seasonal one.

1. Show all themes, then click **Create New Theme** at the end of the list.
2. Type a name, such as `holidayTheme`, and press <kbd>Enter</kbd>. Use letters, numbers and underscores, and don't start with a number. Nowa tells you if a name is empty, already taken or reserved.

The new theme opens for editing in **Seed** mode with a purple seed color, so you can restyle it from one color right away. It isn't applied yet, so your app keeps its current look until you apply the new theme.

## Apply a theme

Click a theme in the list and the **Active** label moves to it. The active theme is the one your app starts with and the one the board shows. Nowa saves your choice with the project.

In a new project, your app doesn't switch between light and dark by itself: it uses the **Active** theme until you give people a way to switch. To add a dark mode button, see [Switch themes while the app runs](theme-styles.md#switch-themes-while-the-app-runs).

## Rename or delete a theme

Right-click a theme.

- **Rename**: type the new name and press <kbd>Enter</kbd>. Nowa updates every place in your app that uses the theme, so nothing breaks.
- **Delete**: removes the theme. If other parts of your app use it, Nowa lists them and asks before it deletes. You can't delete the **Active** theme: **Delete** is greyed out and says **The applied theme**, so apply another theme first.

## Edit colors

A theme colors your app by role. Instead of painting each widget, you decide what your main color, your accents and your backgrounds are, and each widget uses the role it needs. The **Colors** section shows the main roles as tiles: **Primary**, **Secondary**, **Tertiary** and **Surface**. Each tile also shows its matching "on" color, the one used for text and icons on top of it.

1. Click a tile. A popup opens, such as **Edit "Primary"**.
2. At the top, choose the role on the left, or its "on" color on the right.
3. Pick a color. Drag in the color area, use the hue and opacity sliders, pick a color from your screen with the eyedropper, or type a **HEX** code (a six-character color code such as `6200EE`, the kind a brand guide lists) and an opacity (**OP**).
4. Check the result in the swatch at the bottom, then click outside the popup. Widgets that use the role have already changed on the board.

<video controls playsInline preload="metadata" width="100%">
  <source src="/videos/docs/design/design-themes-video.mp4" type="video/mp4" />
</video>

![The Themes panel next to the Edit "Primary" popup: its title with the reset icon, the Primary role on the left of the top bar and its on-color on the right, the color area with the hue and opacity sliders, the eyedropper with the HEX (6F4E37) and OP (100%) fields (highlighted), and the Primary swatch at the bottom.](/img/docs/design/design-themes-2.png)

Not sure which role is which? Here's what each one is for.

| Role | What it's for |
|---|---|
| **Primary** | Your main color, the one people see most: prominent buttons, the floating action button, selected and active states. |
| **Secondary** | An accent for less prominent parts, such as filter chips. |
| **Tertiary** | A contrasting accent that balances the other two or draws attention to something, such as an input field. |
| **Surface** | The background of your screens. |
| **Error** | Error messages, such as a text field's "Enter a valid email". |
| **Shadow** | The shadows under raised widgets, such as cards and buttons. |
| "On" colors, such as **On Primary** | Text and icons on top of that color. Pick one that's easy to read against it. |

To edit another role, click **Add color** and choose it, for example **Primary Container** (for parts that need less emphasis than Primary), **Error**, **Outline** (borders) or a **Surface Container** shade. It gets a tile of its own. The reset icon in a popup's header (**Reset**) puts the role and its "on" color back to the palette's own colors.

## Choose light or dark, fixed or seed

Below the tiles, four settings decide how the whole palette is built. If you're starting fresh, **Seed** is the quickest route to colors that look good together: pick one color and the theme works out the rest.

| Setting | What it does |
|---|---|
| **Brightness** | **Light** or **Dark** for this theme's colors. |
| **Mode** | **Fixed** starts from a standard set of light or dark colors and applies the roles you edit. **Seed** builds a full, matching palette from one color. |
| **Seed Color** | Seed mode only. The color the palette grows from, such as the main color of your logo. |
| **Scheme Variant** | Seed mode only. The character of the palette, see below. |

Switching **Brightness** turns every color you haven't edited into its light or dark version, in either mode. Colors you've set yourself stay exactly as you chose them, so check that they still read well after the switch.

Switching **Mode** carries your main color over: your **Primary** color becomes the **Seed Color**, and the other way round.

| Scheme Variant | What you get |
|---|---|
| **Tonal Spot** | Soft, muted colors. Used when you don't pick a variant. |
| **Fidelity**, **Content** | Colors that stay close to your seed, even a very bright one. |
| **Vibrant** | The most colorful version of your main color. |
| **Expressive** | A main color that drifts away from your seed, for variety. |
| **Neutral** | Nearly gray, with a hint of color. |
| **Monochrome** | Shades of gray only. |
| **Rainbow**, **Fruit Salad** | Playful palettes in which your seed's own color doesn't appear. |

It's safe to experiment: step through the variants and watch the board, then undo with <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> if you liked the earlier look better.

## Edit text styles

**Typography** lists the 15 text styles your app uses, grouped as **Display**, **Title**, **Headline**, **Body** and **Label**, each in Large, Medium and Small. Every row shows the style's weight and size, so you can see your whole type scale at a glance.

| Group | Use it for |
|---|---|
| **Display** | The biggest text on a screen: short, important words or numbers, such as a price or a score. Works best on large screens. |
| **Headline** | Short, eye-catching text on smaller screens, such as a screen's main heading. |
| **Title** | Shorter text that should stand out a little, such as a card's title or a section name. |
| **Body** | Longer text, such as a description or an article. Body Medium is the default style for text. |
| **Label** | Small, practical text, such as captions. Button text uses Label Large. |

1. Optional: click **Default Font** to set one font for the whole theme. Every style uses it unless you give the style a font of its own. See [Fonts and icons](fonts-icons.md).
2. Expand a group, then click a style to open its editor.
3. Set **Font**, **Weight** (and **Italic**), **Size**, **Line height**, **Spacing** (between letters), **Color** and **Line** (underline, strikethrough or overline). **More** holds the rest, such as shadows. Type in the sample at the top to try your own words. Every text that uses the style changes with it.

If you don't see **Default Font**, the theme was set up in code in a different way, as can happen in an imported project. Set **Font** on each style instead, or ask Nowa AI to set the font.

To start one style over, hover its row and click the reset icon (**Reset**), or click **Reset the style** in its editor. Once you've customized any style, a refresh icon appears next to **Typography**: **Reset all to default** puts all 15 back.

## Style buttons, fields and other widgets {#style-text-fields-and-buttons}

**Widgets** sets the look of each kind of widget across your whole app, so every button, text field, app bar or switch matches without styling each one.

1. Search, such as `button`, or open a group, such as **Buttons** or **Inputs and selection**.
2. Click a widget, such as **Elevated Button** (every **Button**), **Icon Button** or **Text Field**, and change its settings, such as a button's colors, elevation and border. A sample in your theme follows each change.

A widget you've styled shows how many settings it changes, such as **3 set**, and is listed under **Customized**. To start it over, hover it and click the reset icon (**Back to Material's**).

New buttons and icon buttons follow these styles from the start. To check or change which style a button uses, see [Connect buttons to the theme](theme-styles.md#connect-buttons-to-the-theme).

## Widgets that keep their own color

Most widgets you add start with your theme's look. A new text, button or icon has no color of its own, so it follows the theme. Boxes are the main exception: a **Container**, whether you add it as a widget or draw it with the **Shape** tool, starts light gray. A few other widgets, such as **TabView**, and many templates bring fixed colors of their own too.

A widget follows the theme as long as its color field shows a role's name, such as `primary`, or the name of a color from a [theme extension](#edit-theme-extensions), such as `brand`. Once you give a widget its own color, picked in the color picker or typed as a HEX code, it keeps that color when you edit the theme. The same goes for a text style you've cut loose from the theme. That's handy for a one-off accent, and it's usually the reason when a widget doesn't change with your theme.

To find them, select a screen and check **Selection colors** in **Details**: an icon marks each color that doesn't come from the theme. To bring a widget back, pick one of the theme's colors for it, or a theme text style. See [Use theme colors and text styles](theme-styles.md).

## Edit theme extensions

A theme extension is an extra set of values your theme carries beyond the standard roles, such as your brand colors. If your themes have extensions, the editor has a **Material** tab first, with everything above, then one tab per extension, named after the set, such as `AppColors`, with its **Colors**, **Text styles** and **Other values**. A color and its "on" color, such as `brand` and `onBrand`, share a tile.

To give this theme an extension your project already has, click **+** next to the tabs (**Add an extension**) and pick it.

To create a new extension, ask Nowa AI in **Agent** mode, for example: "Add a theme extension with my brand colors, #0F766E and #F59E0B." Then open **Themes** and check that the new tab is there. Nowa supports up to 8 theme extensions in a project.

## Add themes to a project that has none

Projects you create in Nowa come with themes. A project without Nowa's theme setup or a theme of its own, such as some you import, shows an error in the **Themes** panel and a **Create Theme Setup** button.

1. Click **Create Theme Setup**. A dialog lists the files Nowa will add.
2. Click **Create**.

Nowa adds a light and a dark theme (`lightTheme` and `darkTheme`) and the `AppState` global state, which lets your app switch between them while it runs (see [Switch themes while the app runs](theme-styles.md#switch-themes-while-the-app-runs)). It skips any of these it finds already in your project. Once the panel reloads, you can edit colors and text styles as described above.

:::tip
Or ask Nowa AI: "Use a warm orange as the primary color and make the headlines bold." Then check the result in **Themes** and on the board. With the Figma connection on, it can also turn your Figma colors and text styles into your theme. See [Connect Figma and Supabase to Nowa AI](../ai/connectors.md).
:::

## Next steps

- [Use theme colors and text styles](theme-styles.md) on your widgets.
- [Fonts and icons](fonts-icons.md): pick a Google Font or import your own.
- [Change widget properties](properties.md).
