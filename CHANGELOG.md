# CHANGELOG

All notable changes to NecroActuarial will be documented here.

---

## [2.4.1] - 2026-05-30

- Hotfix for a divide-by-zero in the casket futures hedge ratio calculator when CME pork bellies correlation drops below threshold — was causing quotes to NaN out in certain rural TX zip codes (#1337)
- Patched CDC WONDER API pull to handle the new 2024 underlying cause-of-death field renames; mortality curves were silently falling back to national averages for about 3 weeks and I only noticed because a funeral home in Flagstaff complained their quotes seemed too cheap
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added elevation-weighted age adjustment layer to the hyperlocal mortality model — zip codes above 4,500ft now correctly discount cardiovascular mortality risk rather than inheriting flatland baselines (#892)
- Reworked the pre-need contract amortization schedule to support variable-length inflation lock periods; the old approach was hardcoded to 15 years which made zero sense for states with longer statutory pre-need trust periods
- Improved cemetery land capacity arbitrage signal by pulling parcel-level GIS data where available instead of relying purely on county assessor estimates — makes a real difference in land-constrained metro areas
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Fixed chronic disease index blending logic for zip codes that straddle county lines; it was double-weighting diabetes prevalence in split zips and producing mortality curves that were way too pessimistic (#441)
- Switched the CME futures feed from the old polling approach to a proper websocket connection — quote latency is noticeably better now and we're not hammering their API every 15 seconds like an animal

---

## [2.2.0] - 2025-08-19

- First pass at cemetery land capacity arbitrage; the model can now factor in remaining interment capacity at the zip level to adjust long-horizon pricing — when a cemetery is within ~8 years of sellout it actually changes the risk profile pretty significantly
- Overhauled the mortality curve fitting pipeline to use a proper Gompertz-Makeham parameterization per zip cluster instead of the janky piecewise linear thing I had before; curves are smoother and the tail behavior is finally defensible (#338)
- Added export to the standard pre-need contract XML format that most of the state regulators actually want to see
- Miscellaneous bugfixes and internal refactoring