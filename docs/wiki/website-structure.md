# Website Structure

## Page Narrative

The single-page site follows this order:

1. Publication header and resources
2. Full presentation video
3. Abstract, contributions, and key results
4. Integrated system architecture
5. Compliant hardware and assembly
6. Geometric and semantic perception
7. Manifold-constrained motion planning
8. Traversal capability videos
9. Four autonomous plant experiments
10. Proceedings citation and acknowledgments

The visual direction is a neutral IEEE-style research site with restrained
Michigan blue, maize, and botanical-green accents.

## Experiment Mapping

The experiment numbering follows the manuscript and supplied media:

| Experiment | Specimen | Type | Goal | Plant image |
| --- | --- | --- | --- | --- |
| 1 | Dracaena | Artificial | State | `plant_5.png` |
| 2 | Monstera deliciosa | Live | Visibility | `plant_6.png` |
| 3 | Ficus lyrata | Live | State | `plant_2.png` |
| 4 | Olea europaea | Artificial | Visibility | `plant_3.png` |

`plant_1.png` and `plant_4.png` are not experimental specimens and are excluded.

## Media Pipeline

`scripts/build_media.sh` converts ignored source media into committed web
assets under `static/media/`.

- Source figures in `static/new_images/figures/` are authoritative; figures are
  not extracted from the PDF.
- Diagrams use the supplied PNG files. Large photographic composites use the
  supplied JPEG alternatives.
- The five-minute presentation retains audio.
- Demo, experiment, and assembly derivatives are muted H.264 MP4 files.
- Long experiment runs become complete approximately 30-second timelapses.
- The four assembly recordings become one approximately 60-second overview.
- GIF result rotations become controllable MP4 loops with static posters.

## Approved Technical Wording

- The camera is an Intel RealSense D405 camera incorporating the D401 depth
  module.
- Demonstrated traversal includes 7–33 mm stems, branch junctions up to 90
  degrees, and curves with radii as tight as 50 mm.
- Mean one-way Chamfer distance is 3.85 mm for artificial specimens and
  13.36 mm for live specimens.

## Open Publication Items

- All five authors are affiliated with the University of Michigan Department
  of Robotics.
- The public code release is
  [UM-ARM-Lab/stembot](https://github.com/UM-ARM-Lab/stembot).
- Funding and acknowledgment wording is author-provided and shown on the site:
  ONR Grant N00014-24-1-2036, NSF grants IIS-2113401 and IIS-2220876, and USDA
  NIFA National Robotics Initiative project award no. 2026-67021-46039.
- No dataset-release link or patent-status wording is shown.

## Citation

- The default displayed and copied BibTeX is an IROS 2026 `@inproceedings`
  entry, with pages `2634--2641`. Title, author order, venue, year, and page
  range were verified against the public
  [proceedings PDF](https://events.infovaya.com/uploads/documents/e5/52/232610-1326.pdf)
  on 2026-12-04; the venue is printed on page 2634, and the final page is 2641.
- The existing citation key is retained, and `{STEMbot}` is protected against
  BibTeX title case conversion. No DOI is included because the supplied source
  does not establish one.
- The header, citation introduction, and BibTeX `url` retain
  [arXiv:2607.07873](https://arxiv.org/abs/2607.07873) for open access.
- The copy button reads `#bibtex` directly; no separate citation is maintained
  in JavaScript.
