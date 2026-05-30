# Relationshapez: Chaos Game

This is a browser-based app for exploring the **chaos game** on regular polygons.

<https://relationshapez.github.io/chaos_game/>

## Files

- `index.html` — the main interactive browser tool
- `README.md` — repository overview and usage guide
- `LICENSE` — MIT license text

## How to Use

Open `index.html` in a web browser, or visit the hosted URL above.

1. Enter the number of polygon vertices in the `N` box.
2. Enter a ratio in the `r` box, or press **Optimal** to insert the standard optimal packing ratio for that value of `N`.
3. Press **Animate** to begin plotting points.
4. Use the speed slider to control how quickly points are added.
5. Use the point-size slider to change the displayed size of the plotted points.
6. Press **Pause** to stop the animation. While paused, you can drag to pan, use a mouse wheel/trackpad to zoom, or pinch-to-zoom on touch devices.
7. Press **Animate** again to continue. The view recenters automatically before animation resumes.
8. Press **Reset** to clear the current picture and start again.

At the slowest speed, the app highlights the current point and the randomly selected vertex before plotting the next point. This makes the rule of the game visible step-by-step while still preserving the accumulated plotted points.

## Optimal Ratio Formulas

The chaos game repeatedly moves a fraction `r` of the distance from the current point toward a randomly chosen vertex of a regular `N`-gon.

For regular polygons, commonly cited “optimal” or “kissing” ratios are chosen so the smaller self-similar copies just touch without overlaps. The app uses the following formulas:

For `N ≡ 0 (mod 4)`:

```text
r = 1 / (1 + tan(pi / N))
```

For `N ≡ 2 (mod 4)`:

```text
r = 1 / (1 + sin(pi / N))
```

For `N ≡ 1 or 3 (mod 4)`:

```text
r = 1 / (1 + 2 sin(pi / (2N)))
```

These formulas are often discussed in connection with optimal chaos-game packings for regular polygons and Sierpiński `N`-gons.

## Notes for Students

The chaos game is surprising because each step is random, but the long-term picture can become highly structured. Different values of `N` and `r` produce different levels of overlap, gaps, symmetry, and self-similarity.

Good starting experiments include:

- `N = 3` with `r = 0.5`
- `N = 4` with the optimal value
- `N = 5` with the optimal value
- `N = 6` with the optimal value
- changing `r` slightly above or below the optimal value

Try pausing after many points have been plotted, then zoom into a detailed region. The repeated smaller copies are often easier to see when the point size is small.

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
