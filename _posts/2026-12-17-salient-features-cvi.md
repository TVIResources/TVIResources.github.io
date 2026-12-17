---
title: "Salient Features Studio for CVI: Creating High Contrast Visual Supports"
excerpt_separator: "<!--more-->"
date: 2026-12-17
categories:
  - blog
tags:
  - CVI
  - instructional materials
  - visual access
  - accessibility
  - SVG
  - lesson design
search: exclude
comments: true
share: true
read_time: true
related: true
---

Students with cortical visual impairment (CVI) often benefit from materials that make the most important visual features clear and consistent. The [Salient Features Studio for CVI](https://github.com/mrhunsaker/Salient-features-for-CVI) is a local first application that helps educators create high contrast visual teaching stimuli. It lets you select an object, generate a family of images, and review how each version highlights one selected visual feature with a red outline.

<!--more-->

## Why Salient Features Studio helps

- It supports CVI informed instruction by focusing attention on salient visual features instead of extra visual clutter.
- It gives TVIs a faster way to draft teaching images for familiar objects, routines, and vocabulary.
- It keeps the workflow local and reviewable, which is important when educators need control over materials and student context.
- It produces editable SVG files and PNG images, so materials can be refined for the individual learner.

## What educators and students gain

- Students gain images that are easier to interpret because one key feature is emphasized at a time.
- TVIs gain a practical tool for building custom visuals that match a learner's visual access and instructional goals.
- Teams gain a shared way to discuss which features matter most for recognition, such as shape, outline, color, or a distinctive part.
- Families and classroom staff gain consistent visuals that can be reused across lessons, routines, and communication supports.

## Features

The [Salient Features Studio documentation](https://mrhunsaker.github.io/Salient-features-for-CVI/) explains the full workflow. An educator selects an object from a structured dictionary, chooses an AI provider, and requests a family of images. Each variant emphasizes one selected visual feature with a red outline while trying to keep the overall object design consistent.

The application returns a ZIP archive containing editable SVG artwork, rendered PNG files, and a manifest describing the generated variants. This makes it easy to keep the draft, review it, and make changes before using it with a student.

The current dictionary includes five starter entries: shell, train, cat, mug, and elephant. The project is intentionally small and transparent about its scope. The documentation also reminds educators that generated artwork and feature descriptions are drafts for review, not assessments, diagnoses, or universal prescriptions.

## Classroom and instructional use cases

- **Object recognition lessons:** Create image sets that highlight one salient feature at a time for a familiar object.
- **Vocabulary support:** Pair a high contrast image with a word, symbol, or tactile object during literacy or communication activities.
- **Routine supports:** Build visuals for common items in a classroom routine, such as a cup, backpack, or favorite toy.
- **CVI team planning:** Use generated variants to discuss which feature a student notices first and which version is easiest to interpret.
- **Material adaptation:** Start with a generated SVG, then simplify colors, remove clutter, or adjust contrast in an editor before printing or displaying.

## Teaching and workflow tips

- Choose objects that are meaningful to the student and already part of daily routines.
- Review every generated image before use. Check that the highlighted feature is accurate and not visually confusing.
- Show one clear variant at a time, then compare variants only when the student is ready.
- Pair the image with real object experience, movement, and language when possible.
- Keep notes about which features the student responds to so future materials are more consistent.

## Getting started

The [Quick start guide](https://mrhunsaker.github.io/Salient-features-for-CVI/getting-started/quickstart/) walks through the full setup. A typical workflow is:

1. Install and launch the application.
2. Configure an AI provider.
3. Select an object from the dictionary.
4. Generate a feature set.
5. Review the SVG, PNG, and manifest files before using the materials with a student.

Because the output includes editable SVG files, you can make final adjustments in your preferred vector editor to match the student's visual needs.

## Example workflow images

These screenshots show the kind of step by step workflow used when creating salient feature materials.

![Step 1 in the Salient Features Studio workflow](/assets/images/salient-features-cvi/step1.png)

![Step 2 in the Salient Features Studio workflow](/assets/images/salient-features-cvi/step2.png)

![Step 3 in the Salient Features Studio workflow](/assets/images/salient-features-cvi/step3.png)

![Step 4 in the Salient Features Studio workflow](/assets/images/salient-features-cvi/step4.png)

![Step 5 in the Salient Features Studio workflow](/assets/images/salient-features-cvi/step5.png)

![Step 6 in the Salient Features Studio workflow](/assets/images/salient-features-cvi/step6.png)

![Step 7 in the Salient Features Studio workflow](/assets/images/salient-features-cvi/step7.png)

## Customization and contribution

Salient Features Studio for CVI can help TVIs create more intentional visual materials, but it works best as part of professional judgment and team collaboration. If you use the project, consider contributing dictionary entries, classroom examples, review checklists, or documentation that explains how materials were adapted for real learners. You can follow the project and share feedback through the [Salient Features Studio for CVI repository](https://github.com/mrhunsaker/Salient-features-for-CVI).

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
