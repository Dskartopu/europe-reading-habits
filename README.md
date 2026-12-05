# How much does Europe read, and why do people not read?

A three-step data story about reading habits across Europe, built in R with ggplot2 and made interactive with ggiraph. **Students and lecturers voted it the best visualisation in the Data Visualisation course** (MSc Statistics and Data Science, Leiden University, 2025).

**→ [Explore the interactive version](https://dskartopu.github.io/europe-reading-habits/)** · [Read the analysis with code](analysis.md)

![Books read, share of non-readers by country, and reasons for not reading](figures/combined-1.png)

## The story

1. **How much do people read?** The share of people who read 0, fewer than 5, 5–9 or 10+ books in the last year, by country.
2. **Where do people not read?** A map of the share of people who read no books.
3. **Why not?** The main reasons non-readers give: no interest, no time, cost, difficulty or other reasons.

In the interactive version, hovering over a country highlights it in all three charts at once, so you can follow one country through the whole story.

## Design choices

- **One colour scale for reading.** The bar chart and the map use the same blues, so dark always means less reading.
- **Sorted bars.** Countries are ordered by the share of non-readers and by "no interest", so patterns stand out without reading every label.
- **Colour-blind-safe palette.** The reasons chart uses the Okabe–Ito palette.
- **Missing data shown, not hidden.** Countries without data are grey on the map.

## Tools

R · eurostat · dplyr · tidyr · ggplot2 · sf · patchwork · ggiraph · R Markdown

## Run it yourself

```r
install.packages(c("eurostat", "dplyr", "tidyr", "ggplot2", "sf",
                   "patchwork", "ggiraph", "htmlwidgets", "rmarkdown"))
rmarkdown::render("analysis.Rmd")
```

The data download from Eurostat on the first run. The interactive page is saved to `docs/index.html`.

## Team

Made with Aylin Karapanar. I led the stacked bar charts; we designed the story and the other charts together.

## Data

Eurostat, EU statistics on income and living conditions (EU-SILC): [ilc_scp28](https://ec.europa.eu/eurostat/databrowser/view/ilc_scp28/default/table) (number of books read) and [ilc_scp30](https://ec.europa.eu/eurostat/databrowser/view/ilc_scp30/default/table) (main reason for not reading). Country borders from Eurostat GISCO.
