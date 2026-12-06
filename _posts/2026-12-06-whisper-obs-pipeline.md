---
title: "Whisper OBS Pipeline: Local Captions for Screen Reader Demonstrations"
excerpt_separator: "<!--more-->"
date: 2026-12-06
categories:
  - blog
tags:
  - accessibility
  - screen readers
  - transcription
  - captions
  - OBS
  - workflow
  - instructional materials
search: exclude
comments: true
share: true
read_time: true
related: true
---

Teachers of students with visual impairments often create software demonstrations where they speak while a screen reader speaks at the same time. Standard captioning tools usually mix those voices into one confusing track, which makes the final transcript hard to read and hard to trust. The [whisper-obs-pipeline project](https://github.com/mrhunsaker/whisper-obs-pipeline) solves this problem with a local, multi-engine transcription workflow that keeps the microphone and screen reader audio separate and produces a labeled transcript you can review.

<!--more-->

## Why whisper-obs-pipeline helps

- It protects meaning in screen reader demonstrations by keeping the teacher voice and the screen reader voice as separate labeled streams.
- It supports privacy because audio is processed on your own machine, and model downloads can be prepared ahead of time for offline use.
- It reduces cleanup time by producing plain text transcripts and SubRip caption files that are ready for review.
- It builds confidence through comparison and fusion, so you can see where engines agree and where a decision needs attention.

## What educators and students gain

- Students get clearer access to recorded lessons because captions can show who said what, such as `[MRH]` for the teacher and `[NVDA]` for the screen reader.
- Teachers gain a practical way to make training videos, software walkthroughs, and distance lessons easier to follow.
- Educational teams gain reusable caption files (`.srt`) and transcript files (`.txt`) that can support media libraries, lesson archives, and accessibility reviews.
- Families and support staff gain transcripts that make it easier to revisit instructions without replaying an entire video.

## Features

The [whisper-obs-pipeline documentation](https://mrhunsaker.github.io/whisper-obs-pipeline/) describes a pipeline built for real accessibility workflows. It starts with an OBS recording that contains separate audio streams. The recommended setup uses stream 0 for the full mix, stream 1 for the microphone, and stream 2 for desktop or screen reader audio. The pipeline extracts those tracks as 16 kHz mono WAV files, then runs selected speech recognition engines on the same audio.

The Python application registers eleven speech recognition engines. Seven core engines run by default, and optional engines can be added when you need them. Each engine writes its own transcript output, which makes it possible to compare results instead of relying on a single guess. The comparison report helps you spot disagreement, and the fusion step combines the best available readings into one final transcript.

The fusion process is designed to be auditable. It uses agreement first, then applies a constrained language model only when voting cannot decide between candidate readings produced by the engines. The model cannot invent new transcript text. The project also records decisions in `final/decisions.json`, which is helpful when you need to review important words, commands, or screen reader labels.

The final deliverables are easy to use. For a recording named `demo.mkv`, the pipeline can produce `demo.final.txt` and `demo.final.srt` beside the original recording. It can also keep per-engine outputs, preprocessed audio, and comparison reports in a project folder named after the recording.

## Classroom and training use cases

- **Screen reader lesson captions:** Record a lesson on using NVDA or another screen reader, then produce captions that distinguish your instruction from the screen reader speech.
- **Software walkthrough archives:** Create a searchable transcript for training videos about IEP tools, braille software, or learning management systems.
- **Assistive technology coaching:** Share a captioned recording with a student, family member, or paraprofessional so they can review the exact steps after a live session.
- **Professional development:** Caption staff training on accessible workflows without sending sensitive recordings to a cloud transcription service.
- **Media review and correction:** Use `compare.md` and `decisions.json` to check uncertain names, keyboard commands, and screen reader announcements before publishing a video.

## Teaching and workflow tips

- Record a short test first and confirm that the microphone and screen reader are on separate OBS audio tracks before making a long lesson.
- Use clear labels when you run the pipeline so the transcript matches your speakers, for example the default microphone and screen reader mapping.
- Keep a project vocabulary list for product names, screen reader terms, and student-facing tools, and use it with the dictionary option when supported by the engine.
- Review the final transcript while listening to the original recording, especially for keyboard shortcuts, punctuation, and screen reader output.
- Save the final `.txt` and `.srt` files with the lesson video so students and staff can find accessible materials in one place.

## Getting started

The quickest path is to start with the official [Quick start guide](https://mrhunsaker.github.io/whisper-obs-pipeline/getting-started/quickstart/). The basic workflow is straightforward.

1. Install the project dependencies and `ffmpeg` as described in the documentation.
2. Record in OBS with separate audio streams for the microphone and screen reader.
3. Preview the work with a dry run.
4. Run the pipeline on a folder of recordings.
5. Review the final transcript and caption files.

A typical command looks like this:

~~~bash
uv run translate ~/Videos/recordings --dry-run
uv run translate ~/Videos/recordings
~~~

If your track layout is different, you can set the microphone and screen reader track numbers. For offline environments, the documentation also explains how to prefetch models and run with `--offline`.

## Output files to know

The [output files guide](https://mrhunsaker.github.io/whisper-obs-pipeline/guide/outputs/) is useful when you are deciding what to keep and what to review.

- `demo.final.txt`: the final labeled plain text transcript.
- `demo.final.srt`: the final caption file for video players and editors.
- `demo/audio/`: the extracted microphone and screen reader WAV files.
- `demo/final/decisions.json`: the audit record for disagreement decisions.
- `demo/compare.md`: a readable comparison report.

## Customization and contribution

Whisper OBS Pipeline is a strong fit for TVI and assistive technology workflows because it treats accessible media as a real production need, not an afterthought. If you adapt it for your team, consider sharing OBS recording templates, vocabulary lists for common screen readers, caption review checklists, or lesson archive conventions. You can contribute feedback, documentation improvements, and workflow ideas through the [GitHub repository](https://github.com/mrhunsaker/whisper-obs-pipeline).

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
