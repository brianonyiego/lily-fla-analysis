# Duolingo "Lily" and Foreign Language Anxiety: Statistical Analysis

Analysis of pre/post-test data from a study of Chinese adult EFL learners using Duolingo's AI chatbot "Lily". It examines whether the chatbot reduces **speaking anxiety (FLSAS)** and **listening anxiety (FLLAS)**.

## Research Questions

1. How does Duolingo's AI chatbot "Lily" impact Foreign Language Anxiety (FLA) in Chinese adult EFL learners?
2. What specific features of "Lily" contribute to the reduction of anxiety among learners?
3. How do learners perceive the AI chatbot in reducing FLA compared to traditional language learning methods?

> The quantitative analysis here answers **RQ1** directly. RQ2 is addressed only through theory-informed inference, and RQ3 is not directly measured (no learner-perception data).

## Data

| Dataset | Participants (n) | Variables | Pairable n |
|---|---|---|---|
| Pretest | 30 | 41 | - |
| Post-Test Group A | 15 | 36 | 15 |
| Post-Test Group B | 15 | 39 | 15 |

The three datasets are merged on participant ID. All 30 participants have matched pre and post records, which allows both within-subject (pre vs post) and between-group (A vs B) analyses.

## Instruments

- **FLSAS**: Foreign Language Speaking Anxiety Scale
- **FLLAS**: Foreign Language Listening Anxiety Scale

## Methods

1. **Reliability**: Cronbach's alpha (threshold 0.70; Taber, 2018)
2. **Descriptive statistics**: mean, SD, and mean change (Δ) per group
3. **Paired-sample t-tests**: within-group pre vs post, with Cohen's dz (Kwak, 2023)
4. **ANCOVA**: post-test score as the DV, group (A vs B) as the factor, pretest score as the covariate, with partial η² (Daines, 2024)

All tests are two-tailed with α = 0.05.

## Results: Reliability (Cronbach's α)

| Dataset | FLSAS | FLLAS |
|---|---|---|
| Pretest | 0.861 | 0.741 |
| Post-Test Group A | 0.871 | 0.823 |
| Post-Test Group B | 0.864 | 0.797 |

Both scales exceed 0.70. FLSAS is very reliable (0.861-0.871) and FLLAS is acceptable to good (0.741-0.823).

## Results: Descriptive Statistics

**FLSAS**

| Group | n | Pre M (SD) | Post M (SD) | Δ (SD) |
|---|---|---|---|---|
| A | 15 | 3.043 (0.673) | 2.938 (0.672) | -0.105 (0.364) |
| B | 15 | 2.924 (0.694) | 2.681 (0.676) | -0.243 (0.548) |

**FLLAS**

| Group | n | Pre M (SD) | Post M (SD) | Δ (SD) |
|---|---|---|---|---|
| A | 15 | 3.010 (0.513) | 2.986 (0.665) | -0.024 (0.413) |
| B | 15 | 3.190 (0.465) | 2.805 (0.513) | -0.386 (0.438) |

## Results: Paired-Sample t-Tests

| Scale | Group | t(14) | p | Cohen's dz | Significant |
|---|---|---|---|---|---|
| FLSAS | A | 1.11 | 0.284 | -0.29 | No |
| FLSAS | B | 1.72 | 0.108 | -0.44 | No |
| FLLAS | A | 0.223 | 0.826 | -0.058 | No |
| FLLAS | B | 3.41 | 0.004 | -0.881 | **Yes** |

## Results: ANCOVA (Post-test, adjusted for pretest)

| Scale | Effect | F(1, 27) | p | Partial η² | Significant |
|---|---|---|---|---|---|
| FLSAS | Group | 1.067 | 0.311 | 0.038 | No |
| FLSAS | Covariate (pretest) | 38.131 | < 0.001 | - | Yes |
| FLLAS | Group | 4.482 | 0.044 | 0.142 | **Yes** |
| FLLAS | Covariate (pretest) | 27.104 | < 0.001 | - | Yes |

## Key Findings

- **Listening anxiety:** Group B showed a large, significant within-group reduction (dz = -0.881, p = .004). The group effect also remained significant after controlling for pretest scores (p = .044, partial η² = .142, a large effect by the 0.14 benchmark).
- **Speaking anxiety:** Both groups decreased numerically, more so in Group B, but neither within-group change nor the adjusted group effect was statistically significant.
- Pretest anxiety was a strong predictor of post-test anxiety on both scales.
- Listening anxiety appears more responsive to chatbot-based practice than speaking anxiety, which the literature links to fear of negative evaluation and communication apprehension.

## Interpretation and Theoretical Links

| Framework | Relevance |
|---|---|
| Horwitz et al. (1986) | Speaking anxiety is resistant to brief, low-stakes interventions |
| Zone of Proximal Development / cognitive-affective interaction | Scaffolded, repeated listening practice reduces processing load |
| Self-Determination Theory | Immediate, non-judgmental feedback supports competence and autonomy |
| TAM / gamification | Streaks, adjustable pacing, and control support motivation |

## Practical Recommendations

1. Start with listening-focused chatbot modules (multimodal, graded, adaptive pacing).
2. Gradually add speaking tasks with human-mediated feedback.
3. Build a transfer pathway: self-paced chatbot sessions, peer micro-conversations, instructor-led role plays, then authentic communicative tasks.
4. Monitor with analytics, short perception surveys, and reflective journals.
5. Train teachers to interpret analytics and align chatbot practice with the curriculum.

## Limitations

- Small sample (n = 30; 15 per group).
- Chatbot features were not manipulated, so attributions for RQ2 are inferential only.
- No behavioral logs or feature-exposure measures.
- No direct measure of learner perceptions (RQ3).
- Short intervention period; no follow-up to test durability or transfer.

## Project Structure

> Update this section to match your repository.

```
.
├── data/
│   ├── pretest.csv
│   ├── posttest_group_a.csv
│   └── posttest_group_b.csv
├── analysis/
│   └── analysis.py          # reliability, descriptives, t-tests, ANCOVA
├── figures/
│   ├── flsas_bar_chart.png
│   ├── flsas_ancova_adjusted_means.png
│   └── fllas_ancova_adjusted_means.png
├── requirements.txt
└── README.md
```

## Getting Started

```bash
pip install pandas numpy scipy statsmodels pingouin matplotlib
python analysis/analysis.py
```

## References

- Balemir, S. H. (2009). *The sources of foreign language speaking anxiety and the relationship between proficiency level and degree of foreign language speaking anxiety*. Bilkent University.
- Daines, R. (2024). *Partial Eta Squared*. National University Statistics Resources.
- Horwitz, E. K. (2010). Foreign and second language anxiety. *Language Teaching, 43*(2), 154-167.
- Iftikhar, N. (2025). Mobile-assisted language learning (MALL). *Journal of Applied Linguistics and TESOL, 8*(1), 1038-1045.
- Kwak, S. (2023). Are only p-values less than 0.05 significant? *Journal of Lipid and Atherosclerosis, 12*(2), 89.
- Liu, M., & Xu, H. (2021). Testing effects of foreign language listening anxiety on Chinese university students' English listening test performance. *Frontiers in Psychology, 12*.
- Osman, N. I., & Abdul Rabu, S. N. (2020). Digital game-based language learning. *ASM Science Journal, 13*(3), 56-62.
- Sejnowski, T. J. (2024). *ChatGPT and the Future of AI: The Deep Language Revolution*. MIT Press.
- Taber, K. S. (2018). The use of Cronbach's alpha when developing and reporting research instruments in science education. *Research in Science Education, 48*(6), 1273-1296.
