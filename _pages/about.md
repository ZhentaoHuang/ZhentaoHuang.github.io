---
layout: about
title: About
permalink: /
subtitle: 3D vision and neural rendering · PhD student, University of Guelph, Canada

# Shown in bold under the bio once filled in, for example: Open to research internships from May 2027
availability:

profile:
  image: prof_pic_zhentao.jpg

# The cards at the top of the page. Images are shown at 19:10 and look sharp on phones from about 1000 px wide.
featured_work:
  - title: PhysLayer
    venue: ICME 2026
    summary: Animates a still image from a text prompt with depth-aware physics, no full 3D reconstruction needed.
    image: assets/img/featured/physlayer.jpg
    image_alt: Two frames of a generated animation in which a yellow ball falls through a desert landscape
    paper: https://arxiv.org/abs/2604.23574
  - title: SADH
    venue: Preprint 2026, first author
    summary: A compact 3D shape representation that ties surface patches to an internal skeleton, fitted from raw point clouds.
    image: assets/img/featured/sadh.png
    image_alt: An armadillo model shown as its internal anchor skeleton and as colored groups of surface patches
    paper: https://arxiv.org/abs/2606.07337
  - title: Textured-GS
    venue: Graphics Interface 2025, first author
    summary: Lets color and opacity vary across each Gaussian, improving rendering quality without adding Gaussians.
    image: assets/img/featured/texturedgs.jpg
    image_alt: A single Gaussian whose color and opacity vary over its surface, projected into two camera views
    paper: https://arxiv.org/abs/2407.09733
    code: https://github.com/ZhentaoHuang/Textured-GS
  - title: GSSR
    venue: Preprint 2025, first author
    summary: Places Gaussians evenly along the scene's surface, for more precise geometry and cleaner editing.
    image: assets/img/featured/gssr.png
    image_alt: A scanned snowman figurine beside the Gaussian centers GSSR fits to it, colored by distance error
    paper: https://arxiv.org/abs/2507.18923

announcements:
  enabled: true # set true and edit _news/ to show a news feed
  scrollable: false
  limit: 3

# Lists the papers marked selected = {true} in _bibliography/papers.bib. Leave out the ones already shown as cards.
selected_papers: true

latest_posts:
  enabled: false # set true once you start writing blog posts
  scrollable: true
  limit: 3
---

I build 3D scene representations that are efficient to render and easy to edit, across Gaussian Splatting, neural radiance fields and multi-view stereo. Advised by [Professor Minglun Gong](https://socs.uoguelph.ca/~minglun/).
