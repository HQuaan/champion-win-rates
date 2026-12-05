---
layout: default
title: Champions of the Rift
---

# Champions of the Rift

**Champion win rates, matchup context, and pregame prediction in 2026 professional League of Legends.**

**By Quan Pham** · [Project repository](https://github.com/HQuaan/champion-win-rates)

This report examines Oracle's Elixir professional League of Legends match data from **January 1 through November 20, 2026**. The supplied file has **119,364 rows**; after excluding team-summary records, the player-level analysis contains **99,470 records across 9,947 games**. These data cover the available season through November 20, not the full calendar year.

## Introduction

Champion drafts are contextual: a pick is made for a role, on a side, against an opposing lineup, and within a team. A raw win-rate ranking can hide those differences and can be unstable when a champion has few appearances. This report describes observed champion outcomes, tests an overall champion-lineup/outcome association, and then asks whether pregame pick information predicts held-out game outcomes.

**Research question:** How do observed champion win rates vary across the available 2026 professional games, and how much predictive information do champion, role, side, and same-role opponent picks provide before gameplay?

The unit of analysis is one **player using one champion in one game**. `result` records whether that player's team wins (`1`) or loses (`0`). The other key columns are:

| Column | Meaning in this analysis |
|:--|:--|
| `champion` | The player's selected champion. |
| `position` | The recorded role: top, jungle (`jng`), mid, bot, or support (`sup`). |
| `side` | Whether the player's team is Blue or Red. |
| `gameid` | Game identifier used to keep all ten players together during data checks and model splitting. |
| `league`, `patch` | Competition and game-version context used in the hypothesis test. |
| `goldat15` | The player's recorded gold at minute 15, assessed for missingness. |
| `datacompleteness` | Source label indicating complete or partial game-data coverage. |

Results describe associations in this dataset; they do not establish that choosing a particular champion causes a win.

## Data Cleaning and Exploratory Data Analysis

### Cleaning and unit of analysis

The raw file contains **119,364 rows**, including player records and team summaries. I removed **19,894 team-summary rows** because they are not champion appearances, leaving **99,470 player records** across **9,947 games**. Each game has ten player records, five per side.

| Cleaning step | Result and reason |
|:--|:--|
| Keep the five player roles and remove `position == 'team'`. | Removes 19,894 team-summary rows so every retained row represents one player–champion appearance. |
| Strip whitespace from champion names and treat empty names as missing. | Standardizes category labels; no player records have a missing champion after cleaning. |
| Convert binary indicators, including `result`, to nullable Boolean values. | Preserves unknown outcomes instead of accidentally treating them as losses; no player outcomes are missing in the analysis data. |
| Check `(gameid, participantid)` duplicates, ten-player game sizes, and duration consistency. | No duplicate player-game pairs were found; the checks confirm the game-level structure used in later analyses. |
| Mark nonpositive durations as missing and convert seconds to `game_minutes`. | Makes duration interpretable in minutes while avoiding treating invalid values as real game lengths. |
| Retain missing player statistics, including `goldat15`. | Missing snapshots remain missing rather than being filled with zero or causing otherwise valid champion appearances to be dropped. |

**First five rows of the cleaned player data (relevant columns):**

| gameid | champion | position | side | result | goldat15 |
|:--|:--|:--|:--|--:|--:|
| 13057-13057_game_1 | Sion | top | Blue | 0 | — |
| 13057-13057_game_1 | Wukong | jng | Blue | 0 | — |
| 13057-13057_game_1 | Ahri | mid | Blue | 0 | — |
| 13057-13057_game_1 | Yunara | bot | Blue | 0 | — |
| 13057-13057_game_1 | Braum | sup | Blue | 0 | — |

Here, `—` indicates an unrecorded `goldat15` snapshot, not zero gold. I keep the original player/game fields needed for the later missingness and prediction steps.

### Champion usage and game duration

Ezreal is the most frequently selected champion, with **2,587 appearances**. Across **172 champions**, appearance counts range from 2 to 2,587, so win-rate estimates are based on very different sample sizes. Game duration is concentrated around **30.92 minutes** (the median), with the middle half of games between **27.37 and 34.68 minutes**.

<iframe src="assets/champion-frequency.html" title="Champion appearance frequency" width="100%" height="560" frameborder="0"></iframe>

<iframe src="assets/game-duration.html" title="Distribution of game duration" width="100%" height="500" frameborder="0"></iframe>

### Champion win rates and side

For the displayed champion win-rate ranking, I require at least **30 known outcomes**. This makes the plot easier to read and limits attention to champions with more observations; it does not guarantee precise estimates. Lux has a **61.02%** observed win rate across **118 appearances** among the displayed high-rate champions. The comparison is descriptive and may reflect team strength, patch, role, and matchup composition.

<iframe src="assets/champion-win-rate.html" title="Champion win rates" width="100%" height="560" frameborder="0"></iframe>

For the ten most-played champions, every observed Blue-side rate is higher than its Red-side rate. Rumble has the largest gap, about **9.4 percentage points**. This pattern motivates the later side-aware model features, but it does not show that side or champion selection causes the result.

<iframe src="assets/side-win-rate.html" title="Win rates by side for the ten most-played champions" width="100%" height="560" frameborder="0"></iframe>

### Interesting aggregates: champion use and side-specific rates

This grouped table combines overall performance and side-specific rates for the ten most-played champions. The sample size beside each side rate helps distinguish a rate from the amount of evidence behind it.

| Champion | Appearances | Overall win rate | Blue win rate (n) | Red win rate (n) |
|:--|--:|--:|--:|--:|
| Ezreal | 2,587 | 49.36% | 52.55% (1,235) | 46.45% (1,352) |
| Ryze | 2,452 | 49.76% | 52.68% (1,304) | 46.43% (1,148) |
| Jarvan IV | 2,448 | 51.55% | 55.85% (1,196) | 47.44% (1,252) |
| Xin Zhao | 2,271 | 47.73% | 51.47% (1,121) | 44.09% (1,150) |
| Rumble | 2,237 | 52.62% | 56.78% (1,247) | 47.37% (990) |
| Yunara | 2,102 | 51.14% | 54.96% (1,039) | 47.41% (1,063) |
| K'Sante | 2,083 | 45.18% | 47.57% (1,068) | 42.66% (1,015) |
| Nautilus | 2,080 | 47.26% | 49.24% (989) | 45.46% (1,091) |
| Ambessa | 2,031 | 48.79% | 52.69% (1,059) | 44.55% (972) |
| Vi | 1,929 | 51.74% | 54.16% (962) | 49.33% (967) |

Ezreal leads in appearances but has an overall win rate below 50%; high usage does not mean a champion wins more often. The side-specific rates also show why one overall percentage can hide meaningful descriptive differences.

## Assessment of Missingness

### What is missing, and why it matters

I focus on `goldat15`, a player's recorded gold at minute 15. It is missing in **174 of 9,947 games (1.75%)**, corresponding to **1,740 player records**. Missingness is shared by all ten players in each affected game, so the game is the correct unit for the missingness tests. None of these 174 games ended before minute 15; the shortest lasted **23.13 minutes**. The missing values therefore are not explained by games ending before the requested snapshot time.

Missingness is also strongly associated with the data-coverage label: **96.41%** of games marked `partial` are missing `goldat15`, compared with **0.13%** of games marked `complete`. This points toward a coverage-related explanation, while leaving open whether unobserved values also play a role.

### NMAR assessment

I do not have enough evidence to identify a column as likely **NMAR (Not Missing At Random)**. A possible NMAR mechanism would be that a snapshot is more likely to be omitted because the unobserved gold value itself is unusually high or low, even after accounting for recorded metadata. The observed coverage patterns alone cannot establish that mechanism or rule it out. Source telemetry, a missing-value reason for each game, extraction/API versions, and validation or suppression rules could help distinguish these explanations. If those observed collection variables explain why snapshots are absent, conditioning on them would make a MAR explanation more plausible.

### Missingness by league

The rate varies considerably across leagues. For example, **19.58%** of LPL games and **45.07%** of DCGI games are missing `goldat15`; several smaller leagues have 100% missingness in only a handful of games. The sample sizes matter when interpreting extreme rates.

<iframe src="assets/gold-missingness-by-league.html" title="Gold-at-15 missingness rate by league" width="100%" height="370" frameborder="0"></iframe>

### Permutation test: league

I tested whether game-level `goldat15` missingness depends on league using the total variation distance (TVD) between league distributions for games with missing and observed snapshots. With **10,000 permutations** and Holm adjustment for two tests, the observed TVD is **0.9348** and the adjusted p-value is **0.0002**. At α = 0.05, I reject the null of independence with league. This is evidence of league-related missingness, consistent with different coverage arrangements; it does not by itself establish MAR.

<iframe src="assets/gold-league-permutation.html" title="Permutation null distribution for league missingness" width="100%" height="500" frameborder="0"></iframe>

### Permutation test: playoff status

The missingness rate is **1.71%** in non-playoff games and **1.91%** in playoff games, an absolute gap of **0.206 percentage points**. The Holm-adjusted p-value is **0.5775**, so I fail to reject equal missingness rates at α = 0.05. This does not prove that the rates are identical or that missingness is independent of playoff status.

<iframe src="assets/gold-playoffs-permutation.html" title="Permutation null distribution for playoff missingness" width="100%" height="500" frameborder="0"></iframe>

## Hypothesis Testing

### Question and hypotheses

I test whether champion lineups are associated with game outcomes beyond league–patch and side-balance differences. The test includes all **172 observed champions**, rather than only the frequently played champions shown in the Step 2 display.

- **H₀:** Within each league–patch group, Blue-side win labels are exchangeable across games; champion lineups have no additional association with outcomes under this reference model.
- **H₁:** Blue-side win labels are not exchangeable across games within these groups; champion lineups are associated with outcomes beyond the reference model.

### Statistic and permutation design

The statistic is the **total variation distance (TVD)** between champion distributions among winning and losing player records. TVD compares the full categorical distributions without assigning an order to champion names. Larger values indicate a greater difference.

Each game contributes five player records to each outcome. I keep both lineups intact and shuffle the Blue-side win indicator across games within each league–patch group; the Red result remains its complement. This preserves group-level Blue/Red balance and prevents teammates from receiving conflicting outcomes. I use **10,000 permutations**, seed **81**, and **α = 0.05**. The test assumes game outcomes are exchangeable within league–patch groups under H₀; the grouping itself does not guarantee that assumption.

### Result and interpretation

The observed TVD is **0.0530**. None of the 10,000 shuffled statistics was as large, so the permutation p-value is **p < 0.0001**. I reject the conditional null at α = 0.05: the observed champion distributions differ more than expected under the specified reference model. This is evidence of an association, not a causal champion effect. The statistic is a distance between distributions; **0.0530 is not a 5.3 percentage-point change in win probability**.

<iframe src="assets/champion-outcome-permutation.html" title="Champion outcome permutation distribution" width="100%" height="500" frameborder="0"></iframe>

## Framing a Prediction Problem

I predict `result`, whether the player's team wins or loses, because it directly records the game outcome at the center of the project. This is a **binary classification** problem with one prediction per player–champion appearance. The prediction time is **after champion selection and intended role assignments, before gameplay**.

The baseline uses three nominal, pregame columns: `champion`, `position`, and `side`. The final model adds champion–role and champion–side combinations and the opposing champion in the same role. These picks are available once champion selection is complete. I exclude gold, kills, objectives, game length, and other in-game or post-game information.

My primary metric is **accuracy** because each complete game contributes five wins and five losses, making the player-record classes balanced. I also report win-class F1 as a supplementary metric. To evaluate generalization without putting teammates and opponents from the same game in both partitions, I split by `gameid`: **7,957 games (79,570 records)** for training and **1,990 games (19,900 records)** for held-out testing. This is a random game split, not a test on future patches or seasons.

## Baseline Model

The baseline is a logistic regression pipeline using `champion`, `position`, and `side` (**3 nominal, 0 ordinal, and 0 quantitative features**). A one-hot encoder handles these nominal features and is fit only on the training partition. It produces **179 indicator columns**. A most-frequent dummy classifier provides a **50.00%** held-out accuracy reference.

| Model | Partition | Accuracy | Win-class F1 |
|:--|:--|--:|--:|
| Most-frequent dummy | Held-out test | 50.00% | 0.0000 |
| Logistic regression baseline | Training | 54.21% | 0.5454 |
| Logistic regression baseline | Held-out test | 53.50% | 0.5400 |

The baseline improves held-out accuracy by **3.50 percentage points** over the dummy reference, but its test accuracy remains close to 50%. Champion, role, and side alone provide limited predictive signal. Training on one game-based partition and testing on unseen games limits game-level leakage; players, teams, patches, and series may still appear in both partitions.

The confusion matrix shows that the model predicts both classes only modestly better than chance: it correctly classifies **5,214 of 9,950 losses** and **5,432 of 9,950 wins**.

<iframe src="assets/baseline-confusion-matrix.html" title="Baseline model confusion matrix" width="100%" height="500" frameborder="0"></iframe>

## Final Model

The final logistic regression adds three pregame feature combinations: **champion × role**, **champion × side**, and **champion versus the opposing champion in the same role**. These reflect plausible variation in champion performance by role, side, and matchup. They are associations in historical games, not causal effects.

I tuned regularization strength `C` over **0.01, 0.1, 1, and 10** using **5-fold GroupKFold** on training games only. The selected value was **C = 0.01**, with mean grouped cross-validation accuracy of **53.88%**. I then refit the selected pipeline on all training games and evaluated it on the same held-out games as the baseline.

| Model | Held-out accuracy | Win-class F1 |
|:--|--:|--:|
| Logistic regression baseline | 53.50% | 0.5400 |
| Final logistic regression | **53.75%** | **0.5406** |

The final model improves accuracy by about **0.25 percentage points** and F1 by **0.0006**. This is a small gain, so the richer matchup features do not make game outcomes easy to predict. The comparison is fair because both models use the same held-out games; the result does not establish that any particular matchup causes a win.

## Fairness Analysis

I compare the final model's held-out accuracy for Blue-side and Red-side players. Side is an observable grouping variable in this dataset, not a demographic or protected attribute. For each held-out game, I pair Blue- and Red-side accuracy. The test statistic is the **absolute mean of the per-game Blue-minus-Red accuracy differences**. I use a sign-flip permutation test on those paired differences with **10,000 permutations** and **α = 0.05**.

- **H₀:** The mean paired accuracy difference between Blue- and Red-side players is zero.
- **H₁:** The mean paired accuracy difference is not zero.

| Group | Held-out accuracy |
|:--|--:|
| Blue side | 53.60% |
| Red side | 53.90% |
| Absolute gap | 0.30 percentage points |

The permutation p-value is **0.3426**. I fail to reject equal expected accuracy at α = 0.05. I do not detect a side-related accuracy difference in this test; this is not proof of equal performance. This analysis only compares side and does not evaluate fairness across demographic groups.
