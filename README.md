# Mock Host Inventory — Python Data Generation & Visualization

A Python exercise that **generates a synthetic IT host inventory** (1,500 servers) from rule-based hostnames, parses the encoded fields back into readable attributes, assembles a pandas DataFrame, and visualizes the fleet composition with matplotlib and seaborn.

## What it does
Each hostname encodes three attributes plus a counter — e.g. `LPDEU007` → **L**inux / **P**roduction / **DEU**(Germany) / host #007. The project generates these hostnames against weighted rules, decodes them, and turns the result into charts.

**Weighted distributions used to generate the fleet:**
- **OS:** Linux 40% · Solaris 30% · AIX 20% · HP-UX 10%
- **Environment:** Production 30% · Testing 25% · Staging 25% · Development 10% · Integration 10%
- **Country:** Ireland 30% · Germany 23% · Spain 16% · Italy 16% · France 9% · Norway 6%

## Stack
Python · pandas · matplotlib · seaborn

## Approach
1. **Generate hostnames** — `set_hostnames(n)` builds `n` codes from weighted OS / environment / country pools, appending a zero-padded per-combination counter.
2. **Decode fields** — typed helper functions (`get_os`, `get_environment`, `get_country`) parse each hostname back into readable values via string slicing.
3. **Build the DataFrame** — `set_dataframe(1500)` assembles `hostname`, `os`, `environment`, `country`, and `node` into a pandas DataFrame.
4. **Persist** — export to `hostnames.csv` and reload to confirm round-trip integrity.
5. **Visualize** — one grouped bar chart of environments per country, plus a 2×2 figure:
   - *Type of OS grouped by country* (horizontal bars)
   - *Total Operating Systems* (pie with percentage legend)
   - *Total hosts by country* (horizontal bars with value labels)
   - *Hosts by country grouped by environment* (grouped bars)

## Skills demonstrated
- Clean, modular Python: functions with type hints, string parsing, weighted random generation
- pandas: DataFrame construction, `groupby` / `unstack`, `value_counts`, CSV read/write
- matplotlib / seaborn: multi-panel `subplots`, bar / barh / pie charts, value labels, color palettes

## Files
- `eda_mockdata.ipynb` — the full notebook: generation logic, DataFrame, and all charts.
- `hostnames.csv` — the generated dataset.
