# Baseball Win Probability on Synthetic Games

This R Markdown notebook estimates in-game baseball win probability from simulated pitch-by-pitch data. It compares three forecasts on 180 held-out synthetic games: the pregame probability alone, a baseline Monte Carlo model, and a Monte Carlo model adjusted for pregame team strength.

[Open the R Markdown notebook](synthetic_wp_standalone.Rmd)

## Run the notebook

1. Open the notebook in RStudio.
2. Install the required packages in the R console:

   ```r
   install.packages(c("rmarkdown", "data.table"))
   ```

3. Click **Knit to HTML**.

The notebook generates its own data, fits the models, and embeds the tables and plots in the HTML. All games and pregame probabilities are synthetic.
