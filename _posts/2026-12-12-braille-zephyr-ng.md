---
title: "BrailleZephyr-NG: An Updated Braille Editor"
excerpt_separator: "<!--more-->"
date: 2026-12-12
categories:
  - blog
tags:
  - braille
  - assistive technology
  - open source
  - java
  - instructional materials
search: exclude
comments: true

---

Braille production depends on tools that let a transcriber see and correct the braille, not only the print text. The American Printing House for the Blind released BrailleZephyr as a braille editor with a braille view and an ASCII view side by side. It worked, but it carried an aging build and packaging process that made installation and maintenance harder than necessary.

BrailleZephyr-NG is a modernized fork of that editor. It keeps the side-by-side editing model, updates the build to Gradle 9.9.4 and Java 25, and adds cross-platform packaging for Linux, Windows, and macOS. The source is open, the documentation is published online at [BrailleZephyr-NG documentation](https://mrhunsaker.github.io/BrailleZephyr-NG/), and the installers bundle their own Java runtime.

<!--more-->

## Why BrailleZephyr-NG helps

- **It keeps braille and ASCII in sync:** A change in either view updates the other, so transcribers can catch formatting and translation problems while they edit.
- **It removes the Java setup barrier:** Installers and the AppImage include a runtime, so a classroom computer does not need a separate Java installation.
- **It supports the braille page model:** Line length, lines per page, and margin bells match the way braille is laid out and embossed.
- **It keeps a working tool available:** The fork preserves the original editor while updating dependencies, builds, and documentation.

## What students gain

- A clearer understanding of how braille lines and pages are structured.
- Practice comparing a braille representation with its ASCII equivalent.
- Experience editing and proofreading a document in a keyboard-driven application.
- Confidence with the BRF format used for embossing and with a native editable format.
- A concrete example of how open-source software is maintained and documented.

## Features

BrailleZephyr-NG opens with two synchronized views. The braille view appears on the left and the ASCII view on the right, and typing in either one updates the other. A document can be opened, edited, and saved without leaving the keyboard.

The editor reads and writes two formats. Braille Ready Format (`.brf`) is plain braille text for embossing. The native BrailleZephyr format (`.bzy`) preserves editor settings. Files can be opened from the command line, and recent documents are available from the File menu.

Page layout is controlled from the Format menu. Chars Per Line sets the braille line width and defaults to 40, the standard embosser width. Lines Per Page sets the page height and defaults to 25. The line margin bell, page margin bell, and line end bell give audible feedback as the cursor approaches a boundary, and each bell can be replaced with a custom WAV file.

The View menu can show or hide either pane and lets the user choose the braille font and the ASCII font. The Format menu also includes Rewrap From Cursor for repairing line breaks after an edit.

The modernized build produces Linux deb and rpm installers, a Linux AppImage, Windows installers, a macOS app image, and six self-contained platform jars. The project also publishes a user guide, a full build reference, a code style guide, contributing and security policies, a change log, and generated API documentation.

## Classroom use cases

- **Draft a BRF file for embossing:** Students create a short document, save it as `.brf`, and review the result in both views before sending it to the embosser.
- **Teach line and page limits:** Set Chars Per Line and Lines Per Page to match the classroom embosser, then use the margin bells to show when a line or page is nearly full.
- **Proofread a translated document:** Open an existing BRF file, compare the braille view with the ASCII view, and correct spacing or formatting errors in place.
- **Introduce file formats:** Save the same work as `.bzy` and `.brf`, then discuss what each format preserves and when to use it.
- **Explore open-source maintenance:** Use the change log and build documentation to show how a real project updates dependencies, tests releases, and documents decisions.

## Teaching tips

- **Match the page geometry before the lesson:** Set the line width and page length to the embosser the class actually uses, or the margin bells will give misleading feedback.
- **Start with a short document:** A few lines are enough to teach the synchronized views and the save workflow.
- **Teach the core shortcuts early:** Open, save, save as, undo, redo, and rewrap cover most of the editing work.
- **Use the margin bells on purpose:** Demonstrate each bell, then let students adjust or turn off the ones that distract them.
- **Keep an untouched copy:** Ask students to save a separate working copy before proofreading a BRF file.
- **Confirm the install route:** Decide whether the lab will use the installer, the AppImage, or a jar, and test that route before class.

## Getting started

Prebuilt distributions are produced by the continuous integration workflow and attached to each workflow run. Download them from the [CI artifacts section of the build guide](https://mrhunsaker.github.io/BrailleZephyr-NG/building.html#continuous-integration-and-artifacts), or build the project locally.

On Linux, the AppImage needs no installation:

~~~bash
chmod +x BrailleZephyr-x86_64.AppImage
./BrailleZephyr-x86_64.AppImage
~~~

Deb-based and RPM-based systems can install the packaged build instead. The user guide lists the exact package names and the install location under `/opt/braillezephyr/`.

Windows and macOS users can download the matching installer or app image. On macOS the app is unsigned, so the first launch may require a right-click and Open, or an approval in System Settings.

A self-contained jar also runs on any supported system with Java 25 or newer:

~~~bash
java -jar BrailleZephyr-1.0-linux-x86_64.jar
~~~

To run from source, the included Gradle wrapper downloads the correct Gradle version automatically:

~~~bash
./gradlew run
~~~

The same wrapper can build all platform jars or a native installer for the current operating system:

~~~bash
./gradlew allJars
./gradlew jpackage
~~~

After launch, two views appear side by side. Start typing, or open a file with File, then Open. Save with File, then Save. The first save asks for a name, and the extension chooses the format.

## Documentation and release notes

The [user guide](https://mrhunsaker.github.io/BrailleZephyr-NG/user-guide.html) covers every distribution type, file format, menu, and shortcut. The [building guide](https://mrhunsaker.github.io/BrailleZephyr-NG/building.html) covers prerequisites, Gradle tasks, jpackage, the AppImage, CI artifacts, and troubleshooting. The [change log](https://mrhunsaker.github.io/BrailleZephyr-NG/changes.html) records what changed in the fork, including the move to Gradle 9.9.4, Java 25, Eclipse SWT 3.130.0, restored all-platform jar builds, and the new documentation site.

These documents are generated from the repository and republished on every push to the main branch, so the online copy stays close to the source.

## Customization and contribution

BrailleZephyr-NG is licensed under the Apache 2.0 license, and the bundled braille fonts use the SIL Open Font License 1.1. The project welcomes bug reports, documentation corrections, and code contributions. Useful contributions include embosser setup notes, classroom activities, accessibility test reports, and improvements to the build or packaging workflow.

Report a bug or propose a change through the [BrailleZephyr-NG issue tracker](https://github.com/mrhunsaker/BrailleZephyr-NG/issues), or read the [contributing guide](https://mrhunsaker.github.io/BrailleZephyr-NG/contributing.html) before opening a pull request. Security concerns should follow the private reporting process in the [security policy](https://mrhunsaker.github.io/BrailleZephyr-NG/security.html). 

<!-- Remarkbox - Your readers want to communicate with you -->
<div id="remarkbox-div">
  <noscript>
    <iframe id=remarkbox-iframe src="https://my.remarkbox.com/embed?nojs=true&mode=light" style="height:600px;width:100%;border:none!important" tabindex=0></iframe>
  </noscript>
</div>
<script src="https://my.remarkbox.com/static/js/iframe-resizer/iframeResizer.min.js"></script>
<script>
  var rb_owner_key = "a11e8d2f-cd40-11f0-ad89-040140774501";
  var thread_uri = window.location.href;
  var thread_title = window.document.title;
  var thread_fragment = window.location.hash;

  // rb owner was here.
  var rb_src = "https://my.remarkbox.com/embed" +
      "?rb_owner_key=" + rb_owner_key +
      "&thread_title=" + encodeURI(thread_title) +
      "&thread_uri=" + encodeURIComponent(thread_uri) +
      "&mode=light" +
      thread_fragment;

  function create_remarkbox_iframe() {
    var ifrm = document.createElement("iframe");
    ifrm.setAttribute("id", "remarkbox-iframe");
    ifrm.setAttribute("scrolling", "no");
    ifrm.setAttribute("src", rb_src);
    ifrm.setAttribute("frameborder", "0");
    ifrm.setAttribute("tabindex", "0");
    ifrm.setAttribute("title", "Remarkbox");
    ifrm.style.width = "100%";
    document.getElementById("remarkbox-div").appendChild(ifrm);
  }
  create_remarkbox_iframe();
  iFrameResize(
    {
      checkOrigin: ["https://my.remarkbox.com"],
      inPageLinks: true,
      initCallback: function(e) {e.iFrameResizer.moveToAnchor(thread_fragment)}
    },
    document.getElementById("remarkbox-iframe")
  );
</script>
