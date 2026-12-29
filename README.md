# YouTube Trending Titles: US vs Japan

How do trending video titles differ in style between the US and Japan? I compared 6,351 US and 12,912 Japanese titles using pandas and regex.

## Key findings

- **Japanese titles use far more brackets.** 47% contain brackets such as 【】, 「」 or [], compared with 3.2% of US titles that use [].
- **Japanese titles use more numbers and exclamation marks.** Numbers appear in 52.3% of titles (US: 26.2%) and exclamation marks in 29.8% (US: 10.6%).
- **US titles use more separators.** Pipes and dashes each appear in about 22% of US titles, but in 5% or less of Japanese ones.

| Feature | US (%) | Japan (%) | Gap (points) |
|---|---|---|---|
| Bracket tags | 3.2 | 47.0 | +43.8 |
| Numbers | 26.2 | 52.3 | +26.1 |
| Exclamation marks | 10.6 | 29.8 | +19.2 |
| Question marks | 5.6 | 9.0 | +3.4 |
| Emoji | 1.2 | 4.1 | +2.9 |
| Hashtags | 0.8 | 0.8 | 0.0 |
| Round brackets | 14.1 | 13.4 | -0.7 |
| Dashes | 22.8 | 5.0 | -17.8 |
| Pipes | 22.0 | 4.0 | -18.0 |

## Method

1. Kept each video once
2. Normalized Japanese titles with Unicode NFKC, so full-width and half-width characters are counted the same way
3. Used regex to check each title for nine features
4. Compared the share of titles with each feature

I didn't compare title length, because one Japanese character can carry more meaning than one English letter.

## Also included: US categories

Which category dominates US trending videos? It depends on the measure: Entertainment has the most videos (25.5%), but Music has the most views (38.7%).

## Files

| File | Contents |
|---|---|
| [1_us_jp_comparison.ipynb](1_us_jp_comparison.ipynb) | Final comparison and chart (start here) |
| [2_us_titles.ipynb](2_us_titles.ipynb) | US title features |
| [3_jp_titles.ipynb](3_jp_titles.ipynb) | Japanese title features |
| [4_us_categories.ipynb](4_us_categories.ipynb) | US category analysis |
| [get_functions.py](get_functions.py) | Reusable functions that load any country's data and calculate category shares by appearances, unique videos and views |

## Tools

Python, pandas, regex, unicodedata, matplotlib

## Data

[Trending YouTube Video Statistics](https://www.kaggle.com/datasets/datasnaek/youtube-new) from Kaggle

## Limitations

- The data only includes trending videos, not all YouTube videos
- The periods differ: November 2017 to June 2018 for the US, and February to June 2018 for Japan
- 「」 are often used as quotation marks, so not all of them are tags. 【】 alone appears in about 36% of Japanese titles
- The US notebook shows slightly different figures for pipes and hashtags, because it uses earlier counting rules. The table above has the final numbers
