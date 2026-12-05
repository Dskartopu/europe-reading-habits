How much does Europe read, and why do people not read?
================
Aylin Karapanar & Doğa Selin Kartopu
2025 (cleaned up December 2026)

- [Data](#data)
- [1. How much do people read?](#1-how-much-do-people-read)
- [2. Where do people not read?](#2-where-do-people-not-read)
- [3. Why do people not read?](#3-why-do-people-not-read)
- [The full story](#the-full-story)
- [Takeaways](#takeaways)
- [Source](#source)

This project was made for the Data Visualisation course (MSc Statistics
and Data Science, Leiden University). Students and lecturers voted it
the best visualisation in the course. The data story has three steps:

1.  **How much do people read?** Books read in the last 12 months, by
    country.
2.  **Where do people not read?** A map of the share of people who read
    no books.
3.  **Why not?** The main reasons people give for not reading.

# Data

Both datasets come from Eurostat’s survey on income and living
conditions (EU-SILC) and are downloaded with the `eurostat` package:

- `ilc_scp28`: number of books read in the last 12 months
- `ilc_scp30`: main reason for not reading books

``` r
dir.create("data", showWarnings = FALSE)

get_cached <- function(id) {
  path <- file.path("data", paste0(id, ".rds"))
  if (!file.exists(path)) saveRDS(get_eurostat(id), path)
  readRDS(path)
}

books   <- get_cached("ilc_scp28")
reasons <- get_cached("ilc_scp30")
```

Both tables are broken down by groups (household type, degree of
urbanisation, poverty risk and so on). We keep the national totals only,
so each country gets one figure per category.

``` r
# Keep "TOTAL" in every breakdown column that has one
# (except the column we want to compare: number of books or reason)
keep_totals <- function(df, except = c("n_book", "reason")) {
  for (col in setdiff(names(df), except)) {
    if (is.character(df[[col]]) && "TOTAL" %in% df[[col]]) {
      df <- df[df[[col]] == "TOTAL", ]
    }
  }
  df
}

# Country names: EU members, EFTA countries and Serbia; EU/euro area aggregates are dropped
countries <- bind_rows(eu_countries, efta_countries,
                       tibble(code = "RS", name = "Serbia", label = "Serbia")) |>
  select(code, name)

books_countries <- books |>
  keep_totals() |>
  inner_join(countries, by = c("geo" = "code"))

reasons_countries <- reasons |>
  keep_totals() |>
  inner_join(countries, by = c("geo" = "code"))
```

# 1. How much do people read?

``` r
# Eurostat codes for the number of books, mapped to labels explicitly
book_codes <- c("0" = "0", "LT5" = "<5", "5-9" = "5-9", "GE10" = "10=>")
print(unique(books_countries$n_book))  # GE1 (1 or more) and NRP (no response) are dropped
```

    ## [1] "0"    "5-9"  "GE10" "LT5"

``` r
book_colours <- c("0" = "#0A3161", "<5" = "#2E5EAA", "5-9" = "#73B9EE", "10=>" = "#E1F1FA")

book_data <- books_countries |>
  filter(!is.na(values), n_book %in% names(book_codes)) |>
  mutate(n_book = factor(book_codes[n_book], levels = book_codes)) |>
  group_by(name, n_book) |>
  summarise(values = mean(values), .groups = "drop")   # averages over survey years, if several

# Countries ordered by the share who read no books
country_order <- book_data |>
  filter(n_book == "0") |>
  arrange(desc(values)) |>
  pull(name)

book_plot <- book_data |>
  mutate(name = factor(name, levels = country_order)) |>
  ggplot(aes(x = name, y = values, fill = n_book,
             tooltip = paste0(name, ": ", round(values), "%"), data_id = name)) +
  geom_col_interactive() +
  scale_fill_manual(values = book_colours,
                    labels = c("0 books", "Less than 5 books", "5-9 books", "10 or more books")) +
  coord_flip() +
  labs(title = "Books read in the last 12 months",
       x = NULL, y = "Percentage of people", fill = NULL) +
  theme_minimal() +
  theme(legend.position = "bottom")

book_plot
```

![](figures/book-count-1.png)<!-- -->

# 2. Where do people not read?

``` r
europe <- get_eurostat_geospatial(output_class = "sf", resolution = "20",
                                  nuts_level = 0, year = 2021)

# If the download failed, use the local NUTS shapefile instead
if (is.null(europe)) {
  europe <- st_read("data/NUTS_RG_01M_2021_3035.shp/NUTS_RG_01M_2021_3035.shp",
                    quiet = TRUE) |>
    filter(LEVL_CODE == 0) |>           # country borders only
    rename(geo = NUTS_ID) |>
    st_transform(4326)                  # longitude/latitude, to match coord_sf()
}

no_books <- book_data |>
  filter(n_book == "0") |>
  left_join(countries, by = "name")

map_data <- europe |> left_join(no_books, by = c("geo" = "code"))

map_plot <- ggplot(map_data) +
  geom_sf_interactive(aes(fill = values,
                          tooltip = ifelse(is.na(values), paste0(NAME_LATN, ": no data"),
                                           paste0(name, ": ", round(values), "% read no books")),
                          data_id = name)) +
  scale_fill_gradient2(low = "#E1F1FA", mid = "#2E5EAA", high = "#0A3161",
                       midpoint = 50, limits = c(0, 100), na.value = "#CCCCCC") +
  coord_sf(xlim = c(-25, 45), ylim = c(34, 72)) +
  labs(title = "Share of people who read no books",
       fill = "% of people\n(grey = no data)") +
  theme_void() +
  theme(legend.position = "bottom")

map_plot
```

![](figures/map-1.png)<!-- -->

# 3. Why do people not read?

``` r
# Eurostat reason codes, mapped to labels explicitly
reason_codes <- c(DIF = "Difficulty", FIN = "Financial reasons", OTH = "Other",
                  NTIME = "No time", NINT = "No interest")
print(unique(reasons_countries$reason))  # check every code is in reason_codes
```

    ## [1] "DIF"   "FIN"   "NINT"  "NTIME" "OTH"

``` r
okabe_ito <- c("#E69F00", "#56B4E9", "#009E73", "#F0E442", "#0072B2")

reason_data <- reasons_countries |>
  filter(!is.na(values), reason %in% names(reason_codes)) |>
  mutate(reason = factor(reason_codes[reason], levels = reason_codes)) |>
  group_by(name, reason) |>
  summarise(values = mean(values), .groups = "drop")

# Countries ordered by the share who say they have no interest
interest_order <- reason_data |>
  filter(reason == "No interest") |>
  arrange(desc(values)) |>
  pull(name)

reason_plot <- reason_data |>
  mutate(name = factor(name, levels = interest_order)) |>
  ggplot(aes(x = name, y = values, fill = reason,
             tooltip = paste0(name, ", ", reason, ": ", round(values), "%"),
             data_id = name)) +
  geom_col_interactive() +
  scale_fill_manual(values = okabe_ito) +
  coord_flip() +
  labs(title = "Main reasons for not reading", x = NULL,
       y = "Percentage of non-readers", fill = NULL) +
  theme_minimal() +
  theme(legend.position = "bottom")

reason_plot
```

![](figures/reasons-1.png)<!-- -->

# The full story

``` r
combined <- (book_plot + map_plot) / reason_plot
combined
```

![](figures/combined-1.png)<!-- -->

The interactive version highlights a country across all three charts
when you hover over it. It is saved as a web page in `docs/`, which
GitHub Pages can publish.

``` r
dir.create("docs", showWarnings = FALSE)
interactive <- girafe(
  ggobj = combined, width_svg = 14, height_svg = 14,
  options = list(
    opts_hover(css = "filter: brightness(1.15); cursor: pointer;"),
    opts_hover_inv(css = "opacity: 0.3;"),
    opts_tooltip(css = "background: white; color: #333; padding: 8px; border-radius: 8px;"),
    opts_sizing(rescale = TRUE),
    opts_toolbar(position = "topright")
  )
)
htmlwidgets::saveWidget(interactive, "docs/index.html", selfcontained = TRUE,
                        title = "Reading habits across Europe")
```

# Takeaways

- Reading varies widely across Europe, with Northern and Western
  European countries reading the most.
- In most countries, the main reason for not reading is lack of interest
  rather than cost or difficulty, so making books cheaper alone would
  not close the gap.

# Source

Eurostat (EU-SILC), datasets `ilc_scp28` and `ilc_scp30`. Country
borders: Eurostat GISCO.
