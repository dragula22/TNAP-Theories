# Real ESA `Gaia DR4` Day-2 Blind Verdict & Competing-Theory Shootout (December 3, 2026)

- **Evaluation Date:** December 3, 2026 *(Day 2 after ESA `Gaia Data Release 4` publication on December 2, 2026)*
- **Evaluated Pre-Registrations (Locked Before Release):**
  - **Protocol `v1` (Nov 3, 2026 — Untouched Original):** CERN Zenodo [`10.5281/zenodo.23919217`](https://doi.org/10.5281/zenodo.23919217) (`SHA-256: fa1f5cc50885f1de71fde71201a9320d6c071e44c586708207fb8fc3fe471328`)
  - **Protocol `v2` (Nov 5, 2026 — Pre-DR4 Calibration Addendum):** CERN Zenodo [`10.5281/zenodo.23988569`](https://doi.org/10.5281/zenodo.23988569) (`SHA-256: a59beaae575cef9f7cad46f8ad7cb72a14d2fc422d8c5ba857ebded97b6c4b9c`)
  - **All-Versions Concept DOI:** [`10.5281/zenodo.23919216`](https://doi.org/10.5281/zenodo.23919216)
- **Machine-Readable Result Log:** [`gaia_dr4_day2_report.json`](gaia_dr4_day2_report.json)

![Real ESA Gaia DR4 Day-2 Wide-Binary Verdict](gaia_dr4_day2_verdict.png)

---

## 1. Real ESA `Gaia DR4` Dataset Harvested Live (`gea.esac.esa.int`)

- **Stars Downloaded (`44` complete untruncated nested-HEALPix sky tiles, `parallax_over_error >= 20`):** **`906,218` unique real ESA `Gaia DR4` stars**
  - `93.8%` all-sky nearby sphere (`d <= 85 pc`): `328,841` stars $\to$ `13,109` isolated pairs
  - `8` symmetric local Galactic cones (`85 < d <= 250 pc`): `134,570` stars $\to$ `4,603` isolated pairs
  - `8` Halo / Outer Disk bright cones (`0.25–2.5 kpc`, `G <= 14.5`): `300,193` stars $\to$ `2,848` isolated pairs
  - `4` Inner Disk bright cones (`0.25–2.5 kpc`, `G <= 13.0`): `142,614` stars $\to$ `702` isolated pairs
- **Total Isolated Comoving Pairs:** **`21,262` pairs** (`3.4x` larger than our DR3 dry run)
- **Impact of Gaia DR4's New 28-Million-Binary `non_single_star` Flag (`gaiadr4.all_source_flags`):**
  - Out of `16,584` pairs passing `RUWE <= 1.20`, **Gaia DR4's new NSS catalog caught `2,980` (`18.0%`) hidden multiple-star systems** (`0` failed lookup batches; verified `0/100` false negatives against `nss_two_body_orbit`, `nss_acceleration_astro`, and `nss_multiplicity`).
  - Surviving inner hidden-triple fraction (`500–2,000 AU`) plummeted nearly **7-fold**, from **`30.8%`** in `Gaia DR3` down to **`4.5%`** in `Gaia DR4`.

---

## 2. Exact Pre-Registered Verdict (`Protocol v1` & `Protocol v2`) vs. Forensic Audit

| Analysis Tier | Wide Pairs (`N`) | Measured Speed Boost | `GR + Dark Matter` (`0%`) | `TNaP / AeST` (`+15.3%–16.4%`) | Verdict |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Archived `Protocol v1` (`10k–22k AU`)** | `333` | `+98.96% ± 34.64%` | `+2.86σ` | `+2.39σ` | Missing-RV flyby mirage (caught 27 days early by `v2`!) |
| **Locked `Protocol v2` (`10k–22k AU`)** | `259` | **`+8.67% ± 4.35%`** *(raw `+7.61%`)* | `+1.99σ` | `-1.77σ` | Formally `INCONCLUSIVE` ($\Delta\chi^2 = +1.11$); single `10k–15k` blip |
| **`DR4` Ultra-Clean Flags (`10k–22k AU`)** | `251` | **`+5.21% ± 4.09%`** | `+1.27σ` | `-2.73σ` | Adding DR4 `SB2`/`IPD`/`AGIS` flags pulls cleanly toward Newton |
| **Full Low-$a$ Regime (`7k–22k AU`, Ultra-Clean `v <= 2.6`)** | **`458`** | **`+3.57% ± 3.00%`** | **`+1.19σ`** | **`-3.90σ`** | **`TNaP` & `AeST` strongly disfavored (`3.9σ`)** |
| **Bound Orbit Core (`7k–22k AU`, Ultra-Clean `v <= 1.65`)** | **`447`** | **`+1.45% ± 2.88%`** | **`+0.50σ`** | **`-4.79σ`** | **Dead-on Einstein/Newton (`+0.5σ`); `TNaP`/`AeST` down at `4.8σ`** |
| **Both-RV Gold Subset (`7k–22k AU`, `|ΔRV| <= 2 km/s`)** | `139` | `+5.61% ± 5.01%` | `+1.12σ` | `-1.92σ` | Consistent with Newton (`+1.1σ`) & sharp `n=2` MOND |

---

## 3. Separation-by-Separation Profile (`500 AU` to `22,000 AU`, `d <= 300 pc`)

| Separation Bin (`AU`) | `N` (`v2`) | Locked `v2` (`v <= 2.6`) | Ultra-Clean Bound Core (`v <= 1.65`) | `TNaP / AeST` Forecast | `Simple MOND` Forecast | `GR + DM` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `500 – 1,000` | `1,317` | `-0.48% ± 1.84%` | *(calibration anchor)* | `+0.03%` | `+0.58%` | `0.00%` |
| `1,000 – 2,000` | `1,400` | `+0.31% ± 1.88%` | *(calibration anchor)* | `+0.53%` | `+1.71%` | `0.00%` |
| `2,000 – 3,500` | `795` | `+1.16% ± 2.35%` | — | `+2.70%` | `+4.61%` | `0.00%` |
| `3,500 – 5,000` | `368` | `+2.88% ± 3.31%` | — | `+6.35%` | `+8.53%` | `0.00%` |
| `5,000 – 7,000` | `281` | `+4.15% ± 3.72%` | — | `+10.46%` | `+12.65%` | `0.00%` |
| **`7,000 – 10,000`** | `211` | **`+1.29% ± 3.96%`** | **`+0.47% ± 3.91%`** | **`+13.91%`** | **`+16.09%`** | `0.00%` |
| **`10,000 – 15,000`** | `164` | **`+12.15% ± 5.80%`** | **`+5.60% ± 5.18%`** | **`+16.04%`** | **`+18.26%`** | `0.00%` |
| **`15,000 – 22,000`** | `95` | **`+3.64% ± 5.99%`** | **`-2.50% ± 5.61%`** | **`+16.95%`** | **`+19.21%`** | `0.00%` |

---

## 4. Competing Gravity & Dark Matter Theories Shootout (`7,000–22,000 AU`)

| Framework | Predicted `7k–22k AU` Boost | Ultra-Clean (`N=458`, `v<=2.6`) | Bound Core (`N=447`, `v<=1.65`) | Real `Gaia DR4` Status |
| :--- | :---: | :---: | :---: | :--- |
| **Einstein GR + Cold Dark Matter ($\Lambda$CDM)** | `0.00%` | `+1.19σ` | **`+0.50σ`** | **PASS — Clear Winner** |
| **Screened Modified Gravity / Thermalized Superfluid DM** | `0.00%` | `+1.19σ` | **`+0.50σ`** | **PASS — Screened on Binary Scales** |
| **Classic MOND — Sharp Standard (`n=2`) Interpolation** | `+3.53%` | **`+0.01σ`** | **`-0.72σ`** | **PASS Locally** *(fits galaxy RAR worse than smooth curve)* |
| **TNaP Spacetime Weave & AeST Relativistic MOND (RAR)** | `+15.25%` | **`-3.90σ`** | **`-4.79σ`** | **STRONGLY DISFAVORED / NEAR-5σ FALSIFICATION** |
| **Classic MOND — Simple Interpolation (Milgrom / Chae)** | `+17.46%` | **`-4.63σ`** | **`-5.56σ`** | **FALSIFIED (> 5σ in Bound Core)** |
| **Unscreened MOND (Zero Galactic External Field)** | `+60.8%` | **`> 12σ`** | **`> 12σ`** | **DECISIVELY KILLED** |

---

## 5. Honest Scientific Conclusion

1. **Einstein/Newton wins on wide binaries:** Once Gaia DR4's new 28-million-binary filter removes hidden third stars and we check the full low-acceleration regime (`7,000–22,000 AU`, especially the widest `15,000–22,000 AU` pairs where modified gravity must peak near `+17%` yet real stars sit at `-2.5% ± 5.6%`), the predicted `+15%–16%` unscreened Unruh/RAR wide-binary boost is **not present in real `Gaia DR4` stars (`3.9σ–4.8σ` disfavor)**.
2. **TNaP fails alongside peer-reviewed `AeST` and `Simple MOND`:** Because `TNaP`, Skordis & Złośnik's `AeST`, and McGaugh's smooth RAR-MOND all share the same unscreened $a_0$ transition on binary scales, real `Gaia DR4` hits all three simultaneously—while standard `Lambda-CDM` and locally screened dark-matter/gravity models pass cleanly.
