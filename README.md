## QB Completion Percentage Over Expected (CPOE) Analysis — Shotgun vs Under Center

This project analyzes NFL quarterback performance in the 2024 season by comparing **Completion Percentage Over Expected (CPOE)** when passing from shotgun formation versus under center.

### Overview

- Uses [`nflfastR`](https://github.com/nflverse/nflfastR) to load play-by-play data from the 2024 NFL season.
- Filters pass attempts with a minimum threshold to ensure data reliability.
- Calculates CPOE separately for shotgun and under center formations.
- Visualizes QBs’ relative performance with team logos and player names.
- Utilizes `ggrepel` to intelligently position labels with curved arrows pointing to player data points, minimizing overlap.
- Incorporates logos from `nflplotR` for team branding.

### Visualization

- **X-axis:** CPOE Under Center (%)
- **Y-axis:** CPOE Shotgun (%)
- Each point represents a quarterback’s average CPOE by formation.
- Dashed lines at zero help distinguish positive/negative performance.
- Diagonal dotted line indicates equal CPOE in both formations.
- Smooth regression line illustrates overall trend.

### Requirements

- R packages:
  - `nflfastR`
  - `nflplotR`
  - `dplyr`
  - `tidyr`
  - `ggplot2`
  - `ggrepel`

### Usage

1. Install required packages if not already installed:

   ```r
   install.packages(c("dplyr", "tidyr", "ggplot2", "ggrepel"))
   # nflfastR and nflplotR can be installed from GitHub:
   # install.packages("devtools")
   devtools::install_github("nflverse/nflfastR")
   devtools::install_github("maksimhorowitz/nflplotR")
