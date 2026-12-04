# Project Memory Log

Newest entries appear first.

## 2026-12-04

- Drafted the default IROS 2026 proceedings citation, verified against the
  public Infovaya PDF (pp. 2634–2641), while retaining arXiv for open access.
  Preserved the citation key and protected STEMbot capitalization; omitted an
  unverified DOI. Prepared on a separate branch for review.
- Replaced the acceptance/location header with the author-requested “Nominated
  for IROS Best Paper Award on Agri-Robotics 2026” and linked the award name to
  the supplied IEEE Spectrum URL. Recorded that the destination covers 2022
  awards and is not verification of the author-provided 2026 nomination.

## 2026-07-13

- Updated the public site to link to the live arXiv preprint,
  [arXiv:2607.07873](https://arxiv.org/abs/2607.07873), and restored the
  citation block with the arXiv BibTeX as the interim citation until final IROS
  proceedings metadata is available.

## 2026-07-09

- Replaced the funding TODO with author-provided acknowledgement language for
  ONR Grant N00014-24-1-2036, NSF grants IIS-2113401 and IIS-2220876, and USDA
  NIFA National Robotics Initiative project award no. 2026-67021-46039.
- Removed the provisional IROS BibTeX from the public citation section; the site
  now states that the arXiv preprint citation and BibTeX are coming soon, with
  final IROS proceedings metadata to follow when available.

## 2026-06-26

- Removed lab-specific author affiliations from the site; all five authors are
  shown under the University of Michigan Department of Robotics only.
- Moved the five-minute presentation video to the first main page section and
  updated the public code link to
  [UM-ARM-Lab/stembot](https://github.com/UM-ARM-Lab/stembot).

## 2026-06-25

- Replaced the affiliation placeholder with linked Michigan Robotics, ARM Lab,
  and Hybrid Dynamic Robotics Lab affiliations.
- Recorded author mappings: all authors are affiliated with Michigan Robotics;
  Zachary Charlick and Dmitry Berenson are also affiliated with ARM, while
  Nilay Roy Choudhury and Xiaonan Huang are also affiliated with Hybrid Dynamic
  Robotics.

## 2026-06-24

- Rebuilt the project-page content plan around the supplied manuscript and
  authoritative source figures, with no PDF figure extraction.
- Recorded the experiment mapping: Dracaena/1, Monstera/2, Ficus/3, and
  Olea/4; plant images 1 and 4 are intentionally unused.
- Added a reproducible pipeline for browser-safe figures, videos, posters, and
  paper distribution assets.
- Replaced inherited project content with a responsive STEMbot publication
  narrative covering hardware, perception, planning, traversal, experiments,
  presentation video, and provisional citation.
- Updated the Git workflow to push completed, validated commits by default
  unless the user explicitly opts out; force-pushing remains prohibited.
- Added an atomic Git commit workflow requiring `[codex]`-prefixed commit
  subjects, task-scoped staging, staged-diff review, and validation before
  commit.
- Established the repository-level agent guidance and persistent wiki policy.
- Recorded the STEMbot paper-site purpose, reported IROS 2026 acceptance, and
  pending-provisional-patent sensitivity.
- Documented that the repository currently retains Nerfies template content and
  that new local assets require review before publication.
