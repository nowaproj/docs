---
title: Images, video, animations and web content
description: Show pictures, video, YouTube, Lottie and Rive animations, web pages, HTML and Markdown, choose how a picture fits its box, and see which widgets need a package or a real device to preview.
sidebar_label: Images, video and web content
keywords: [image, svg, video player, youtube player, lottie, rive, web view, webview, html, markdown, pick image, upload image, asset, network image, animation, play video, flutter_svg, fit, cover, contain, background image, blend mode, tint, captions, image url]
---

Pictures, videos and animations make an app feel alive: a photo on every recipe, a lesson video, a little animation when an order goes through. Add them from the [Library](../../design/library.md) (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd>). Most take a web address or a file from your project's assets. Most need a package, and a few show a stand-in on the board until you play or run your app.

| Widget | Shows | Source | Needs a package |
|---|---|---|---|
| **Image** | A picture | **Network**, **Asset** or **Bytes** | No |
| **SVG** | A vector image | **Network** or **Asset** | Yes |
| **Video Player** | A video file | **Network** or **Asset** | Yes |
| **YouTube Player** | A YouTube video | A video ID | Yes |
| **Lottie** | An animation (`.json`) | **Network** or **Asset** | Yes |
| **Rive** | An animation (`.riv`) | **Network** or **Asset** | Yes |
| **Web View** | A web page | An address | Yes |
| **Html** | Text written in HTML | What you type | Yes |
| **Markdown** | Text written in Markdown | What you type | Yes |

A package is a ready-made add-on that gives your app an extra ability, such as playing YouTube videos. When you add a widget that needs one with <kbd>Enter</kbd> or **Insert**, Nowa opens **Add Missing Dependencies**: click **Add**, and Nowa installs the package and places the widget. If you drag the widget in instead, nothing asks: **Problems** lists the missing package, and **Hot Fix** in **Details** adds it. See [Add a widget that needs a package](../../design/add-widgets.md#add-a-widget-that-needs-a-package).

## Add an image {#image}

An **Image** shows a photo, an illustration or a logo. It starts with a sample photo from the web, so you can style it before your own picture is ready.

1. Add an **Image** from the Library.
2. In **Details**, choose where the picture comes from:
   - **Network**: paste a web address in **Url**. It must open the image itself, not a web page that contains it.
   - **Asset**: click **Pick Image**, then choose a file from your project, or click **Upload Image** to add one from your computer. Nowa adds it to your project's assets and picks it. A picture in your assets ships inside your app, so it shows even without an internet connection. See [Images, videos and other files](../../design/assets.md).
   - **Bytes**: a picture held in memory, such as a photo the user picked in your app. Link it to a variable: see [Pick photos or videos](../../logic/popups.md#pick-photos-or-videos).
3. Set **Fit** to choose how the picture fills its box. It starts at `cover`; [Choose how a picture fits its box](#fit) compares the options.

![The Pick Image popup (highlighted) opened from a selected Image on the Asset tab: the Upload Image button, the Search box and the project images dusk.png, lake.png and sunrise.png with thumbnails. Next to it, Details for the Image with the Source tabs (Network, Asset) and the Pick Image button highlighted.](/img/docs/reference/reference-media-1.png)

**Color** and **Blendmode** tint the picture. With a **Color** alone, the picture turns into a flat shape in that color, which is handy for one-color icons and logos. To tint a photo instead, also pick a **Blendmode** such as `multiply` or `darken`.

**Error Builder** is what shows when the picture can't load, such as a gray box or an icon, so a broken link never leaves a hole in your design. You can also paste an image onto the board or drag a file from the **Assets** group of the [Library](../../design/library.md), and Nowa creates the Image for you.

## Use a picture as a background {#background-image}

A **Container** can show a picture behind whatever you put inside it, like a photo behind a product name or a pattern behind a sign-in form.

1. Select the Container. The **Shape** tool draws one.
2. In **Details**, hover **Image** and click **+**. The picture's own settings appear underneath: another **Image** row for the picture itself, and **Fit**.
3. If that inner **Image** row is empty, with no **Network** or **Asset** tab yet, hover it and click **+** too. It starts with a sample photo from the web.
4. Set your picture on the **Network** or **Asset** tab, as you would for an Image widget.
5. Choose a **Fit**. It starts at `cover`, which fills the whole box.

While a picture is set, the Container's **Color** row is hidden, but the color stays behind the picture and shows wherever the picture doesn't cover the box, such as with `contain`. To place text or buttons on top of the picture, put them inside the Container: see [Put a widget inside a container](../../design/add-widgets.md#put-a-widget-inside-a-container).

## Choose how a picture fits its box {#fit}

A picture rarely has exactly the shape of its box, so **Fit** decides what gives: the picture's proportions, its edges, or some empty space. You'll find it on an **Image**, a Container's background picture, an **SVG** and a **Lottie**.

| Fit | What you get |
|---|---|
| `cover` | Fills the whole box and keeps the proportions. Edges that don't fit are cut off. Good for photos in cards and headers. |
| `contain` | Shows the whole picture as large as it fits, keeping the proportions. Empty space may show on two sides. |
| `fill` | Stretches the picture to the exact shape of the box, which can squash it. |
| `fitWidth` | Matches the width of the box. The top and bottom may be cut off, or leave empty space. |
| `fitHeight` | Matches the height of the box. The sides may be cut off, or leave empty space. |
| `none` | Keeps the picture's own size, centered. Whatever falls outside the box is cut off. |
| `scaleDown` | Like `contain`, but never makes a small picture bigger. |

On an **Image**, **Default** (no value) works like `scaleDown`.

## Add an SVG {#svg}

An **SVG** is a vector image: it stays sharp at any size, which makes it ideal for logos and for icons the Material set doesn't have.

1. Add an **SVG**. If Nowa shows **Add Missing Dependencies**, click **Add**.
2. Choose **Network** and paste a web address, or choose **Asset** and click **Pick SVG**. Only `.svg` files can be picked or uploaded.
3. Use **Color Filter** to recolor it, and **Fit** and **Alignment** to place it in its box.

An SVG on the **Asset** tab with no file picked shows "No path" on the board. Pick a file and the image appears.

## Play a video {#video-player}

A **Video Player** plays a video file inside your app, such as a lesson in a course app or a short product demo. It starts with a sample video from the web, so you can lay out the screen right away.

1. Add a **Video Player**. If Nowa shows **Add Missing Dependencies**, click **Add**: Nowa adds the player to your project, with the package it needs.
2. On **Network**, paste a direct link to a video file in **Url**, such as one that ends in `.mp4`. A link to a page that plays the video, like a YouTube page, won't work here: use the [YouTube Player](#youtube-player) for those.

   On **Asset**, click **Pick Video** or **Upload Video** to use a file from your project. A video in your assets ships inside your app, so a large file makes your app bigger to download. For long videos, a **Network** link is usually the better choice.
3. **Auto Play** starts the video when the screen opens. **Show Controls Bar** shows the play, pause and seek controls. With both off, the video neither starts by itself nor shows a play button, so keep at least one on.

**Play** and **Instant play** show the video in the web app and the macOS app. In the Windows and Linux apps they show "Plays on macOS, iOS, Android and the web", and a video on the **Asset** tab shows "Asset videos play in the running app". To watch those, [run your app](../../test/run.md).

## Embed a YouTube video {#youtube-player}

A **YouTube Player** plays a YouTube video right inside your app, so people don't have to leave it to watch.

1. Add a **YouTube Player**. If Nowa shows **Add Missing Dependencies**, click **Add**.
2. Under **Controller**, set **Video Id** to the video's ID: the part after `v=` in its link. For `https://www.youtube.com/watch?v=9Q2MZes5lt8`, that's `9Q2MZes5lt8`, which is also what the starter uses. Paste the ID only, not the whole link.
3. Choose how it plays, under **Controller** and its **Params**:

| Setting | What it does |
|---|---|
| **Auto Play**, **Mute** | Start playing as soon as the video loads, and start with the sound off. The starter has **Auto Play** off and **Mute** on. |
| **Start Seconds**, **End Seconds** | The second where playback starts and where it stops. |
| **Loop** | Plays the video again when it ends. |
| **Show Controls**, **Show Fullscreen Button** | YouTube's controls, on unless you change them, and its fullscreen button, off unless you change it. |
| **Enable Caption**, **Caption Language** | Captions, on in English (`en`) unless you change them. Use a two-letter code such as `es` or `fr`. |

Below **Controller**, **Aspect Ratio** sets the player's shape: 16:9, like on YouTube, unless you change it. **Auto Hide Duration** is how long the controls stay before they hide: 3 seconds unless you change it.

## Add a Lottie animation {#lottie}

Lottie animations are vector animations, so they stay sharp at any size. They work well for loading spinners, success checkmarks or an empty screen that says "No orders yet" with a little motion.

1. Add a **Lottie**. If Nowa shows **Add Missing Dependencies**, click **Add**. It starts with a sample animation.
2. On **Network**, paste a link to a Lottie `.json` file. On **Asset**, click **Pick Lottie** or **Upload Lottie**. Only `.json` files are accepted.
3. **Type** is **Loop**, the default, or **Once**. **Boomerang** plays the animation forward and then backward. **Fit** sets how it fills its box.

[LottieFiles](https://lottiefiles.com) has animations you can download.

## Add a Rive animation {#rive}

Rive animations are made in the [Rive](https://rive.app) editor. One file can hold several artboards, each with its own animations, so you choose which one to play.

1. Add a **Rive**. If Nowa shows **Add Missing Dependencies**, click **Add**. It starts with a sample animation.
2. On **Network**, paste a link to a `.riv` file. On **Asset**, click **Pick Rive** or **Upload Rive**. Only `.riv` files are accepted.
3. After the file loads, choose an **Artboard**. If that artboard has state machines, a **State Machine** list appears too. The lists show what the file contains.

If Nowa can't read the file, **Details** shows "Error loading Rive file" instead of the lists, and a web link that doesn't open keeps loading. Check the link, or pick the file again.

## Show a web page {#web-view}

A **Web View** shows a web page inside your app, such as your booking page, your terms of service or a help center you already have online.

Add a **Web View**. If Nowa shows **Add Missing Dependencies**, click **Add**. Set the address in **Url**. It starts at `https://nowa.dev`. If you leave out `http`, Nowa adds `https://`. Run your app to see the page. **Play** loads it too in the web app and the macOS app. On Windows and Linux, in Nowa and in your app, it shows a button that opens the page in the browser instead.

## Show HTML {#html}

**Html** turns HTML, the language web pages are written in, into formatted text with headings, bold text, lists and links. Use it for content you already have as HTML, such as an article from your blog.

Add an **Html** widget. If Nowa shows **Add Missing Dependencies**, click **Add**. Type or paste your HTML in its **Html** field. It starts as `<h1>Hello World</h1>`.

## Show Markdown {#markdown}

Markdown formats plain text with a few simple marks, such as `#` for a heading and `**bold**` for bold. It's a quick way to show formatted text, such as a recipe's steps or an answer in a FAQ, without designing each line.

Add a **Markdown** widget. If Nowa shows **Add Missing Dependencies**, click **Add**. Type or paste your Markdown in **Data**. It starts as `# Hello World`. **Shrink Wrap**, on at first, makes the widget only as tall as its text.

Both widgets show on the board as they do in your app. In either text box, type `$` to put a variable into the text. See [Put a value inside text](../../logic/expressions.md#dollar). Double-click either widget on the board to edit its text in place.

## Know what the board shows

Most of these widgets show live on the board. Three show a stand-in there:

- **Video Player**: a black box that says "Designer mode".
- **YouTube Player**: the video's thumbnail and title, loaded from YouTube.
- **Web View**: a page sketch that says "Web view to" and your address, then "Run to preview".

![The home screen on the board with the three stand-ins stacked (highlighted): the Video Player as a black box reading Designer mode with a play icon, the YouTube Player as the video thumbnail with its title (Meet Nowa: the first app builder for profes...), and the Web View as a sketch placeholder reading Web view to https://nowa.dev and Run to preview.](/img/docs/reference/reference-media-2.png)

Press **Play** for a closer look, and [run your app](../../test/run.md) to check the real thing. See [What Nowa can show on the board](../../code/limitations.md).

:::tip Or ask Nowa AI
Try "Show the YouTube video from this link at the top of the lesson screen, muted and without autoplay." See [How Nowa AI works](../../ai/index.md).
:::

## Next steps

- [Images, videos and other files](../../design/assets.md) to import, rename and manage your assets.
- [Run on a device or emulator](../../test/devices.md) to see video and web content for real.
- [Widget catalog](./index.md) for every built-in widget.
