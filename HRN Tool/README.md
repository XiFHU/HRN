# HRN Tool 

    pip install -r requirements.txt
    python app.py          # opens http://127.0.0.1:8770

Keep `app.py` and `index.html` in the same folder. Leaflet and map tiles load from the internet.

1. **Data & map** - upload crash CSV/XLSX and road GeoJSON/GPKG/zipped SHP; choose lat/lon columns
   (and EPSG if coordinates are projected); crashes are snapped to the nearest road within the snap distance.
   A crash equally near two or more segments (e.g. on a crossing or a shared end point) gets one road by a fixed rule
   that does not depend on the order of the road file: the segment whose name matches the crash's street / route
   column (pick *Crash street column* and *Road name column* in Step 1; both are guessed, both optional), otherwise the smallest geometry key. After Build, the count is shown with a *review* table:
   one dropdown per tied crash to choose the segment yourself (kept if the map is built again), plus a CSV.
   **Crash profile** (Step 1, crash file only - no roads needed): a quick screen of the FHWA / NHTSA emphasis areas
   (roadway/lane departure, intersections, pedestrians, bicyclists, motorcyclists, impaired, unrestrained, speeding,
   distracted, young 16-20 and older 65+ drivers, work zones) plus your own groups. Set the severity column (KSI and fatal
   values, switch KSI / Fatal), the date column, and the columns for each data role (vehicle type, crash type, driver
   factor, restraint, driver age, location); the tool suggests them from the names and values and suggests each group's
   values. For each group: crashes, severe crashes, share of severe (s/S), severity rate (s/n), severity ratio
   ((s/n)/(S/N)), one-sided Fisher exact (hypergeometric) p, trend per year (e^b - 1 from ln(severe per year + 0.5)) with flags
   Large share / More severe / Rising / Often together (hover a flag for its meaning; Often together names the partner group). Overlaps: bubble chart (area-proportional Euler layout; numbers exact, areas
   approximate), UpSet chart (exact combinations) and an overlap matrix (count, % and times more than chance = actual overlap / overlap expected if the groups were unrelated). *Use as focus group* fills
   Step 2's custom focus group. Excel export.
2. **Focus** - either *Crash type*: pick any crash column and the values to study, and give the group a name
   (e.g. Severe = K+A+B+C); or *Custom focus group*: one or more conditions on any crash columns, combined with
   OR / AND - text values, number ranges or the standard age groups (e.g. Motorcycle involved = VEH1_TYPE, VEH2_TYPE or
   VEH3_TYPE is Motorcycle; Young driver = DRV1_AGE 16-20). "+ also check VEH2_TYPE, VEH3_TYPE" adds the matching
   columns. The columns used to define the group are left out of the Step 3 scan; the reports state the definition.
   Optional: a second group shown only in the factor table (e.g. KSI = K+A), and a subset restriction.
3. **Factors** - *Focus to work on* repeats what was chosen in Step 2 (crash type values or the custom focus group
   definition, second group and restriction, with a link back to Step 2). With several values, pick *All selected together*
   or one value at a time (e.g. Rear End, then Broadside). Each choice has its own scan and its own ticked factors.
   The second group (e.g. KSI) is counted among the crashes being analysed (e.g. KSI rear-ends).
   Every crash column and road attribute is scanned and shown as a table:
   Category | Factor | Total #, % |
   group #, % of group, Prob. | second group #, %, Prob. Tick a row to use it as a factor.
   Conditions are `= value`, and for numbers the best `>= x` / `<= x`. Columns are ranked by *excess*
   (focus crashes above what the overall rate predicts).
   **Prob.** = 1 - p, p = one-sided Fisher exact (hypergeometric) test of the focus crashes against all crashes,
   i.e. how sure we are the group is over-represented. "Tick rows where Prob. >= 95% and % of group >= 5%"
   selects factors with that rule (either group). With *adjust for many tests (q)* on (default) a row must also
   pass after the Benjamini-Hochberg adjustment over every condition in the scan (q <= 1 - Prob. threshold).
   The scan is exploratory: confirm chosen factors on another period or data set where possible.
   The left panel can be resized by dragging its right edge (double-click resets it).
4. **High-risk network (systemic)** - follows the FHWA systemic approach used by MnDOT, Iowa DOT and the Boston MPO:
   the crash data chose the risk factors in Step 3; Step 4 applies the **road-attribute** factors to **every segment**
   of the network, whether or not it has crashes. Crash-condition factors (lighting, driver, vehicle ...) cannot be applied
   to a road without crashes, so they are listed as the crash profile and not scored.
   - *Weights*: every road factor has a weight (default 1, 0 = off). Presets: *All 1* (count of factors, MnDOT style)
     and *Mountains* (Both 2, Network / Tot Crash 1, Neither 0, from the binomial test with the Column check settings).
     Within a crash type one value per column counts (the highest weight met); Max Score = the highest weight in each
     column, added up. With several crash types the scores add up. *Factors counted* (map filter, pop-up, exports) are
     the same credited factors: one per column, positive weight only; other factors met are listed as "not counted".
   - *Cut-off*: Primary = top 5% of segments by score and Secondary = next 10% (Boston MPO), or score >= a % of the
     Max Score. Ties at a cut-off are all included. Top %: Primary + Secondary must be 100% or less; score %: Primary
     must be at least Secondary. *Rank within* ranks segments separately in each value of a road
     column (facility type, e.g. functional class).
   - The map colours Primary / Secondary / other segments with factors / no factors; crash history is shown in the
     popup but is not used in the score.
5. **Report** (end of Step 4) - Word and Excel: risk factor tables per crash type (Based On by the binomial test,
   weight, NF, pF, pN, pC, Max Score), the crash profile, the HRN summary (per group when ranked within a facility type)
   and the highest scoring segments; the Excel file lists every segment with its score, tier and rank.
   Tick *Include the crash profile* to add the Step 1 crash profile: in Word a section with the emphasis-area table,
   the bubble chart, the UpSet chart and the overlap matrix (landscape page); in Excel the "Profile - ..." sheets
   (emphasis areas, overlap matrix, by year, combinations, pairs, definitions, charts - the chart pictures need Pillow).
   The charts use the groups ticked for the chart in the crash profile.
6. **Simple view (Step 3, default)** - *View: one row per column* shows each column once with Total, focus and KSI
   counts and the strongest value for each. Tick *Use* on the columns to screen (*0 = blank* when 0 means not recorded),
   click a column name or *Values ›* to see every value and tick factors. Switch to *one row per value* for the full table.
   Spelling variants (CITY STREET / City Street, extra spaces or punctuation) are merged when files are loaded;
   different wording (e.g. ALCOHOL INVOLVED vs Alcohol) is kept apart.
7. **Screening (Step 3)** - every column is labelled *ordered* (numbers, ranges, yes/no, severity) or *unordered*
   (text categories such as lighting or road system). Tick *Use* on the columns to screen, then:
   - *Correlation matrix*: Spearman rho across road segments, ordered columns only; the only outcome is the crash type
     being studied (crashes / mi).
   - *Cramer's V*: per crash, unordered columns only; the only outcome is the crash type (yes/no). Click a cell for the cross-tab.
   - *Screening results* (above the table) lists every screened column with its rho, V and overlaps; *Column check*
     opens the per-value binomial page, where values can be ticked as factors directly.
   - Click a row name in either matrix to open that column's values (focus and KSI over-representation per value);
     Esc closes the top window first.
8. **Method comparison (Step 3)** - after building the matrices, *Compare with binomial test* (under Screening results)
   runs the binomial test (Network / Tot Crash / Both, as in the Mountains method) on every screened column and lines it up
   with Spearman rho / Cramer's V. Screening flags a column when |rho| or V >= the threshold (default 0.1) and p < alpha;
   rho's p is computed on the server (t approximation, n - 2 df, as scipy.stats.spearmanr). Cramer's V is bias-corrected
   (Bergsma 2013); a sparse table (Cochran's rule: > 20% of expected counts under 5, or any under 1) is descriptive only
   and cannot flag a column;
   the binomial test flags it when at least one value qualifies. Each column is marked Both methods / Spearman / V only /
   Binomial only / Neither. *Download Excel* gives the table plus every qualifying value.

## Tests

`python -m pytest -q tests` (from the folder with app.py) checks the exact tests against reference values, the HRN
cut-offs and tier boundaries, that *factors counted* match the score, crash count preservation and the tie rule for
crashes equally near two roads. Run it after upgrading any package in requirements.txt (the ranges there are pinned).
