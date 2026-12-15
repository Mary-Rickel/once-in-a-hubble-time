# Once in a Hubble Time

Hello there space traveler! Welcome to the code for **Once in a Hubble Time**, a game that tests how well you know astronomy, from amateur stargazer all the way to tenured professor.

Think you know your stuff? Give it a try. Every correct answer launches your rocket further back toward the beginning of the universe, and the more obscure your answer, the further back you travel. How far back in time can you go?

Remember, your answers are timed (ack!!)! You only have **30 seconds** to answer each prompt.

## How scoring works

Any correct answer counts, but rarer answers are worth more:

| Rarity | Points |
|---|---|
| Naked eye | +10 |
| Binoculars | +30 |
| Telescope | +60 |
| Deep field | +85 |
| Once in a Hubble Time | +100 |

At the end of each round, your score becomes a lookback time, along with the redshift and size of the universe at that moment (calculated using a flat ΛCDM cosmology). A perfect round of the most obscure answers will take you all the way back to the Big Bang. Can you get there?

## How your score becomes a trip through cosmic time

### 1. Points

A round is 7 prompts drawn at random from your tier, so the maximum score is 7 × 100 = **700 points**. Each answer's rarity/complexity (and so its points) is set in `questions.csv`. For now those values are assigned by hand; the plan is to replace them with real player data, so that an answer few players give becomes a rare one.

### 2. Lookback time

Your score is turned into a lookback time by scaling linearly between today and the Big Bang:

$$t_L = \frac{\text{score}}{700}\, t_0$$

where $t_0$ is the age of the universe.

### 3. Size of the universe

The game assumes a flat ΛCDM universe with values from the Benchmark Model (Ryden Intro Cosmology Table 6.2), ignoring radiation to make the math easier: 
* $H_0 = 70$ km s⁻¹ Mpc⁻¹
* $\Omega_m = 0.3$ (which includes baryonic matter $\Omega_{bary} = 0.04$ and dark matter $\Omega_{DM} = 0.26$)
* $\Omega_\Lambda = 0.70$
* $\Omega_{rad} = 0.000084$ (ignoring this term, so setting it equal to zero).
* $\Omega_{0} = 1$ (flat).

The age of the universe at scale factor $a$ is

$$
t(a) = \int_0^{a} \frac{da'}{a' H(a')}
  = \frac{1}{H_0} \int_0^{a} \frac{da'}{\left[ \dfrac{\Omega_{r,0}}{a'^2} + \dfrac{\Omega_{m,0}}{a'} + \Omega_{\Lambda,0}\, a'^2 + (1 - \Omega_0) \right]^{1/2}}
$$

With $\Omega_{r,0} = 0$ and $\Omega_0 = 1$ this integrates exactly:

$$
t(a) = \frac{2}{3 H_0 \sqrt{\Omega_{\Lambda,0}}}\, \sinh^{-1}\!\left( \sqrt{\frac{\Omega_{\Lambda,0}}{\Omega_{m,0}}}\, a^{3/2} \right)
$$

so today's age is $t_0 = t(1) = 13.47$ Gyr, and the lookback time to scale factor $a$ is $t_L = t_0 - t(a)$.

The game sets $t_L = f\, t_0$, where $f$ is your fraction of a perfect score, and inverts for the scale factor and redshift:

$$
a = \left[ \frac{\sinh\big(\kappa\,(1-f)\,t_0\big)}{\sinh(\kappa\, t_0)} \right]^{2/3}, \qquad \kappa = \tfrac{3}{2}\sqrt{\Omega_{\Lambda,0}}\, H_0, \qquad z = \frac{1}{a} - 1
$$


### 4. Size of the universe

The scale factor gives how big the universe was compared with today:

$$a = \frac{1}{1+z}$$

### Examples

| Score | Lookback time | Redshift | Size of the universe |
|---|---|---|---|
| 40 | 1.38 Gyr | z = 0.10 | 91% of today |
| 100 | 3.45 Gyr | z = 0.29 | 78% |
| 200 | 6.90 Gyr | z = 0.77 | 56% |
| 300 | 10.35 Gyr | z = 1.89 | 35% |
| 360 | 12.42 Gyr | z = 4.37 | 19% |
| 390 | 13.46 Gyr | z = 12.6 | 7% |
| 400 | 13.80 Gyr | z = ∞ | the Big Bang |

Because lookback scales linearly with score, half a perfect score only reaches z ≈ 0.8, and the high-redshift universe is reserved for nearly perfect rounds.

The rocket animation is a separate, illustrative route: its stops (Earth, the Solar System, the Milky Way, the Local Group, the Virgo Cluster, Laniakea, cosmic noon, the first galaxies, the first stars, the Dark Ages, the CMB and quantum fluctuations) are evenly spaced and not to scale. The lookback time, redshift and size on the end screen are the physical numbers.

## Help build the game

- **Submit a question:** [https://forms.gle/63VzxpRp39U6VWGo8](https://forms.gle/63VzxpRp39U6VWGo8)
- **Report an answer that should have counted** (missing from the list, or a spelling issue): [https://forms.gle/xCA4knT6vnajGNQe9](https://forms.gle/xCA4knT6vnajGNQe9)

## What's in this repository

| File | What it does |
|---|---|
| `index.html` | The whole game: layout, timer, answer matching, scoring and the rocket animation |
| `questions.csv` | Every prompt and answer, one answer per row |

### Editing the questions

Open `questions.csv` in Excel, Google Sheets or Numbers. The columns are:

- `tier`: `amateur`, `student` or `tenured`
- `prompt_id`: a short unique ID; rows that share an ID form one prompt
- `prompt`: the question text, repeated on every row of that prompt
- `answer`: the answer as it is displayed
- `points`: 10, 30, 60, 85 or 100
- `aliases`: other accepted spellings, separated by `|`
- `note`: the one-line explanation shown after each prompt

In Excel, save with **CSV UTF-8 (Comma delimited)** so symbols like Ω and σ₈ survive. Matching ignores capitalization, spaces and punctuation, and allows one typo in longer answers without digits.

### Running it locally

The page loads `questions.csv`, so open it through a local server rather than by double-clicking the file:

```
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## References

- Carroll, S. M., Press, W. H., & Turner, E. L. 1992, ARA&A, 30, 499: the cosmological constant and the age of the universe
- Hogg, D. W. 1999, arXiv:astro-ph/9905116: definitions of lookback time and other distance measures
- Kolb, E. W., & Turner, M. S. 1990, *The Early Universe* (Addison-Wesley): analytic age–redshift relation for a flat universe
- Planck Collaboration 2020, A&A, 641, A6 (Planck 2018 results. VI. Cosmological parameters): $H_0$, $\Omega_m$ and $\Omega_\Lambda$ used in the game (Table 2, TT,TE,EE+lowE+lensing)

## Credits

Once in a Hubble Time was inspired by [Krillion](https://krillion.io/), the daily trivia game by kp where the rarest correct answer is the "One in a Krillion." Go play it too!

The HTML code for this website was generated with Claude. Questions and answers are verified by the authors and expert reviewers.
