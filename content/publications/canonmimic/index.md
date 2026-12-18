---
title: 'CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids'

# Authors
# `admin` is replaced with the site owner's name and highlighted in author lists.
authors:
  - admin
  - Geng Chen
  - Lingjie Liu

# Author notes (one entry per author, in the same order).
author_notes:
  - 'Equal contribution'
  - 'Equal contribution'

# arXiv submission date (v1).
date: '2026-12-10T00:00:00Z'

# Publication type (CSL). `article` is shown as "Preprint".
publication_types: ['article']

# Publication name. The short form is used in publication lists.
publication: 'arXiv preprint arXiv:2612.17317'
publication_short: 'arXiv preprint'

# Abstract, verbatim from https://arxiv.org/abs/2612.17317
abstract: 'Whole-body motion tracking serves as a core foundation for humanoid motor skills and control. Yet as humanoid hardware diversifies rapidly, existing trackers still require per-robot training, motivating a single policy that generalizes across morphologies and transfers zero-shot to unseen humanoids. Prior cross-embodiment methods train one conditioned policy on real or generated bodies to absorb all variation across robots. However, humanoids differ not only in the physical properties that govern motion, but also in arbitrary interface conventions such as action scaling, reference frames, and default poses. When left unaligned, these conventions become entangled with real dynamics, impeding zero-shot transfer to unseen humanoids. We present CanonMimic, which maps observations, actions, and body descriptions into a canonical interface where every quantity carries a consistent physical meaning across humanoids, isolating genuine physical differences. Built on this canonical interface, we combine procedural body generation across physical properties and joint layouts with a morphology-conditioned policy trained through a differentiable world model. On 16 unseen humanoids, CanonMimic reaches 94.4% zero-shot tracking success, compared with 69.9% for a morphology-conditioned baseline trained on the same bodies.'

links:
  - type: preprint
    provider: arxiv
    id: '2612.17317'
  - type: code
    url: https://github.com/seerier/CanonMimic
    icon: brands/github
  - type: project
    label: Project Page
    url: https://canonmimic.github.io
  - type: custom
    label: Post
    icon: brands/x
    url: https://x.com/Gaoxiang2004/status/2130864100917842015

# The page has no body text, so hide the "0 min read" label.
reading_time: false

# Opening video of the project page (web encode, 1080p, 61 s, 11.9 MB), linked from
# canonmimic.github.io. Autoplays muted in a loop at the top of the page
# (layouts/_partials/page_links_div.html) and in the publication list card
# (layouts/_partials/views/citation.html).
featured_video: https://canonmimic.github.io/static/videos/launch/canonmimic_demo_v6_web.mp4

# Lighter copy of the same video for the narrow home-page card (about 655 CSS px
# wide): 1280x720, 25 fps, no audio, H.264 CRF 26, 3.3 MB (vs 11.9 MB).
# Made from featured_video with ffmpeg:
#   -an -vf "scale=1280:720:flags=lanczos,fps=25" -c:v libx264 -preset veryslow
#   -crf 26 -profile:v high -pix_fmt yuv420p -movflags +faststart
preview_video: preview.mp4

# Featured image: `featured.jpg` in this folder (poster frame of the video above).
# preview_only: it is the video's poster, list thumbnail and share card, and is not
# shown again on the page.
image:
  caption: ''
  focal_point: ''
  preview_only: true
---
