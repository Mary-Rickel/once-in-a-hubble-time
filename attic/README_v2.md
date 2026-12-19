# Once in a Hubble Time

Hello! Welcome to the code for **Once in a Hubble Time**, a game that tests how well you know astronomy, from amateur stargazer all the way to tenured professor.

Think you know your stuff? Give it a try. Every correct answer launches your rocket further back toward the beginning of the universe, and the more obscure your answer, the further you travel. How far back in time can you go?

Remember, your answers are timed! You only have **30 seconds** to answer each prompt.

## How scoring works

Any correct answer counts, but rarer answers are worth more:

| Rarity | Points |
|---|---|
| Naked eye | +10 |
| Binoculars | +30 |
| Telescope | +60 |
| Deep field | +85 |
| Once in a Hubble Time | +100 |

At the end of each round, your score becomes a lookback time, along with the redshift and size of the universe at that moment (calculated in flat ΛCDM). A perfect round of the most obscure answers will take you all the way back to the Big Bang. Can you get there?

## How your score becomes a trip through cosmic time

### 1. Points

A round is 4 prompts drawn at random from your tier, so the maximum score is 4 × 100 = **400 points**. Each answer's rarity (and so its points) is set in `questions.csv`. For now those values are assigned by hand; the plan is to replace them with real player data, so that an answer few players give becomes a rare one.

### 2. Lookback time

Your score is turned into a lookback time by scaling linearly between today and the Big Bang:

$$t_L = \frac{\text{score}}{400}\, t_0$$

where $t_0$ is the age of the universe.

### 3. Redshift

The game assumes a flat ΛCDM universe with $H_0 = 70$ km s⁻¹ Mpc⁻¹, $\Omega_m = 0.3$ and $\Omega_\Lambda = 0.7$, neglecting radiation. In that model the age of the universe at redshift $z$ is

$$t(z) = \frac{2}{3H_0\sqrt{\Omega_\Lambda}}\,\sinh^{-1}\!\left[\sqrt{\frac{\Omega_\Lambda}{\Omega_m}}\,(1+z)^{-3/2}\right]$$

Setting $z = 0$ gives the present age, $t_0 = 13.47$ Gyr. This is a little less than the Hubble time, $1/H_0 = 13.97$ Gyr.

Since $t_L = t_0 - t(z)$, inverting gives the redshift for any lookback time:

$$z = \left[\frac{\sqrt{\Omega_\Lambda/\Omega_m}}{\sinh\!\left(\tfrac{3}{2}H_0\sqrt{\Omega_\Lambda}\,(t_0 - t_L)\right)}\right]^{2/3} - 1$$

### 4. Size of the universe

The scale factor gives how big the universe was compared with today:

$$a = \frac{1}{1+z}$$

### Examples

| Score | Lookback time | Redshift | Size of the universe |
|---|---|---|---|
| 40 | 1.35 Gyr | z = 0.10 | 91% of today |
| 100 | 3.37 Gyr | z = 0.29 | 77% |
| 200 | 6.73 Gyr | z = 0.78 | 56% |
| 300 | 10.10 Gyr | z = 1.91 | 34% |
| 360 | 12.12 Gyr | z = 4.41 | 19% |
| 390 | 13.13 Gyr | z = 12.7 | 7% |
| 400 | 13.47 Gyr | z = ∞ | the Big Bang |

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

## Credits

Once in a Hubble Time was inspired by [Krillion](https://krillion.io/), the daily trivia game by kp where the rarest correct answer is the "One in a Krillion." Go play it too!

The HTML code for this website was generated with Claude. Questions and answers are verified by the authors and expert reviewers.
