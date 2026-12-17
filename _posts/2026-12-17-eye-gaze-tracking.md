---
title: "Eye Gaze Study: A Local Webcam Workflow for Vision and Attention Screening"
excerpt_separator: "<!--more-->"
date: 2026-12-17
categories:
  - blog
tags:
  - CVI
  - assessment
  - eye gaze
  - accessibility
  - instructional materials
  - research
search: exclude
comments: true
share: true
read_time: true
related: true
---

Teachers of students with visual impairments often need a practical way to observe where a student looks during a task, but many gaze systems are hard to use in real classrooms. The [Eye Gaze Study project](https://github.com/mrhunsaker/Eye_gaze_tracking) offers a browser-based workflow that records a student with a laptop webcam while a stimulus video plays, then analyzes gaze afterward. For TVIs and evaluation teams, this means you can gather useful looking behavior information without asking a student to hold still for live calibration.

<!--more-->

## Why Eye Gaze Study helps

- It supports more natural observation because gaze estimation happens after the recording, not during a stressful live setup.
- It runs as a local workflow, which helps teams protect student privacy and keep video on the device used for the study.
- It gives TVIs and related staff a structured way to connect looking behavior to a known stimulus, such as targets, grids, or field maps.
- It produces reviewable outputs like plots, heat maps, fixation data, and CSV exports that can support team conversations.

## What educators and students gain

- Students can participate in a more comfortable screening activity because the session focuses on watching a video, not managing equipment.
- TVIs gain a clearer record of when a student looked, looked away, and returned to a target.
- Assessment teams gain data that can inform instructional decisions, seating, materials placement, and follow up evaluation.
- Families and IEP teams gain plain language evidence that can be paired with direct observation and professional judgment.

## Features

The [Eye Gaze Study documentation](https://mrhunsaker.github.io/Eye_gaze_tracking/) describes a five stage pipeline. Each stage has a clear purpose and can be used in the order that fits your project.

1. **Generate:** Build a controlled stimulus video, such as a five circle movie, tracking grid movie, or field map flash movie. The generator can also create a ground truth JSON log of exact positions and time points.
2. **Record:** Play the stimulus and record the webcam at the same time on a shared clock. Fullscreen playback is supported, and an optional nine point calibration can be used.
3. **Analyze:** Estimate gaze offline from the recording. The app can produce a gaze over time plot, fixations, a cumulative heat map, a visual field gap report, and CSV exports.
4. **Anonymize:** Create a landmark only video with a gaze crosshair and eye and nose landmark dots instead of a face image. This step is important when you need to review or refine data without sharing identifiable video.
5. **Fuse:** Compare gaze samples to the stimulus. Ground truth fusion binds gaze to the known stimulus positions, and a vision language model option can label objects in arbitrary videos when needed.

The project is designed for field use on ordinary laptops. It does not require a GPU workstation or cloud upload of video. The documentation also notes that it is a research and screening aid, not a clinical gaze tracker, which is an important boundary for school teams.

## Classroom and assessment use cases

- **Visual attention checks:** Observe whether a student looks toward a target when it appears in different areas of the screen.
- **CVI informed observation:** Use controlled stimuli to support discussions about visual field access, latency, and return to target after a break.
- **Material design decisions:** Review where a student tends to look before creating classroom displays, AAC layouts, or literacy materials.
- **Team review:** Share plots and anonymized outputs with a multidisciplinary team when discussing next steps for assessment or instruction.
- **Progress monitoring:** Repeat the same stimulus type over time and compare patterns alongside functional classroom data.

## Teaching and workflow tips

- Start with a short session and a simple stimulus so the student can learn the routine.
- Place the laptop at a comfortable height and reduce glare, reflections, and competing visual clutter.
- Use the anonymize step before sharing any recording outside the immediate team.
- Treat the output as one source of evidence and pair it with TVI observation, student history, and educational goals.
- Save the session files in a secure local folder with a clear naming convention that matches your program's data practices.

## Getting started

The project is available on the [Eye Gaze Study website](https://mrhunsaker.github.io/Eye_gaze_tracking/) and the [GitHub repository](https://github.com/mrhunsaker/Eye_gaze_tracking). A practical first run looks like this:

1. Open the [Quick start guide](https://mrhunsaker.github.io/Eye_gaze_tracking/quickstart.html).
2. Serve the app locally or use the published web app.
3. Generate a simple stimulus and ground truth file.
4. Record a short session with the student watching the stimulus.
5. Run the analysis and review the plots, heat map, and exported CSV files.

If you need to share results more broadly, review the anonymization workflow before using any external model.

## Example session frames

These example frames show the kind of recording context used in an eye gaze session.

![Example eye gaze session frame showing a student facing a laptop during a recording](/assets/images/eye-gaze-tracking/img_3221.jpg)

![Second example eye gaze session frame from a recorded study workflow](/assets/images/eye-gaze-tracking/img_3231.jpg)

## Customization and contribution

Eye Gaze Study is a promising tool for TVIs who want better ways to observe visual access and attention. If you try it, consider sharing stimulus ideas, classroom friendly protocols, data review checklists, or accessibility feedback that would help other educators use it safely and responsibly. Contributions and issue reports are welcome in the [Eye Gaze Study GitHub repository](https://github.com/mrhunsaker/Eye_gaze_tracking).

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
