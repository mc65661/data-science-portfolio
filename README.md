# Yu Yishan’s Data Science Portfolio

This repository contains the GitHub Pages site for my University of Macau data science portfolio. It presents my earlier individual Iris analysis and my documented contribution to the completed Ames Team 04 semester project. The research materials are synchronized with the final archive; independent external validation remains future work.

- [Portfolio website](https://mc65661.github.io/data-science-portfolio/)
- [Project repository](https://github.com/mc65661/data-science-project)
- [Reflection, peer feedback and submission evidence](SUBMISSION.md)
- [Ames project methods, data access and reproducibility](https://github.com/mc65661/data-science-project/blob/main/ames-housing/README.md)
- [Research figures, results and evidence map](https://github.com/mc65661/data-science-project/blob/main/ames-housing/results/README.md)

## Site organization and preview

- `index.html`: portfolio content, research question, project status, results, figures, contributions, materials and reflection.
- `portfolio.css`: responsive layout and typography.
- `assets/`: four original archived Ames figures; the earlier Iris plot is stored at the repository root.
- `SUBMISSION.md`: the two public URLs, reflection, actual peer feedback and matching commit evidence.

Open `index.html` to preview locally, or run `python3 -m http.server 8000` from this repository and visit `http://localhost:8000/`. The published site uses GitHub Pages from the `main` branch. The [successful Pages deployment of the peer-feedback redesign](https://github.com/mc65661/data-science-portfolio/actions/runs/47087632236) is preserved.

## Peer feedback and testing

A classmate suggested improving the organization of the portfolio. The [committed improvement](https://github.com/mc65661/data-science-portfolio/commit/fad1f0fe824080d9d76de4ee7e49a16dd443fc8e) made the Ames project the main case, grouped and explained the four charts, and created clearer routes to reproducibility, materials and contributions while retaining Iris. The current publication also makes the completed project status, direct artifact links and reflection accessible.

When checking a release, open the live website as a visitor; verify that the navigation anchors, research and Iris images, full-size figure links and project links work. Check that the layout is readable on both a wide screen and a narrow screen, and verify the latest successful Pages deployment. The [reflection and review record](SUBMISSION.md) preserves the actual feedback and matching commit.

## Responsible sharing

This publication uses team-attributed research figures and model-level results. Raw Kaggle inputs, individual-record outputs, private course documents, student IDs and team photos are intentionally excluded from the current public content. Instructors can review the full course materials through authorized course channels. See [data-access and usage notes](https://github.com/mc65661/data-science-project/blob/main/ames-housing/2-Data%20sets/README.md) for local reproduction.
