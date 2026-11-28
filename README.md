# DNA Anneal

A browser tool for drawing branched DNA substrates (dsDNA, flap, ssFork, dsFork, Holliday junction, hairpin) and **predicting what actually forms when the strands are annealed**.

**English** | [日本語](README.ja.md)

**▶ Open the tool: https://strb-sho7.github.io/dna-anneal/**

Nothing to install. All calculations run in your browser, and sequences are never sent anywhere.

---

## Features

- **Draw the design**: enter each strand (5'→3'). The tool finds complementary regions and draws the branched structure base by base from the regions you choose.
- **Predict the annealing outcome**: an equilibrium calculation estimates which complexes form, and how much of each, as the sample cools from 95 °C.
- **Catch design mistakes**:
  - unintended pairing between complementary regions (competing helices)
  - mobile branch points (Holliday-junction branch migration, 5'/3' flap equilibration)
  - designed regions that overlap each other
  - homodimers and hairpins
  - leftover strands from a wrong concentration ratio
  - arms too short for the working temperature

## How to use

The left column has three tabs (input, results, notes); the right side shows the verdict bar and the figure, which fills the rest of the window. The figure and the prediction update automatically whenever a sequence, a pairing or a condition changes, so there are no buttons to press.

1. **Strands**: enter each strand's sequence (5'→3') and its concentration (µM). With "一括入力はこちらをクリック" (bulk input) you can enter several strands at once, one per line as "name, sequence" or "name sequence" (the name is optional). FASTA and spreadsheet columns (name, sequence, concentration) are recognised too, and pasting several lines into a sequence box opens the same panel.
2. **Pairings to design**: complementary regions are listed as candidates, and a non-overlapping set is checked by default. Adjust the checks so that only the pairings you intend are selected; the checked set becomes the *designed structure*.
3. **Conditions**: set Na⁺ / Mg²⁺ and the working temperature.
4. **Verdict bar (top right)**: always shows whether the design works, e.g. "✓ design yield 99.9%" or "✗ 3 problems". Click it to open the design-check tab.
5. **Figure**: drag to pan; zoom with the mouse wheel or a trackpad pinch. "⛶ 全画面" or the F key shows the figure full-window; press it again or Esc to return. Bases are shown as letters, each strand as a continuous coloured band running 5′→3′, and unpaired bases as faint letters. The prediction is overlaid (toggle with "予測を重ねる"):
   - arm formation badges (green ≥90%, orange 60–90%, red <60%; arms below 90% also get their base-pair lines in that colour)
   - ⇄ on mobile branch points. Click it to list the positions the branch point can take with their populations, and step through them with ◀ ▶ (or the ← → keys); the figure redraws at the chosen position, starting from the most populated one.
   - red dashed boxes around competing pairings
6. **Results and notes tabs on the left** (clicking the verdict bar opens the results check):
   - **Design check**: ✗ for problems, ⚠ for warnings, ✓ when nothing is found
   - **Arms**: fraction formed, ΔG, isolated Tm, T50 in context
   - **Cooling curves**: fraction of each arm and each complex versus temperature
   - **Complexes**: equilibrium concentrations at the working temperature
   - **Experimental tips**: general guidance on buffers, concentrations, checking stoichiometry and the annealing procedure, with references (also reachable from "条件の決め方" in the conditions panel)
   - **Model & references**

If no pairing is checked, the tool predicts the most stable structure; "予測構造を設計に採用" in the verdict bar selects it as the design.

## Model

- The tool searches every strand combination for antiparallel helices (Watson–Crick pairs; isolated single mismatches are allowed). It enumerates compatible sets of helices to build partition functions, then solves mass action for the equilibrium concentration of each complex. This follows the same multistrand approach as NUPACK (Dirks et al. 2007), in simplified form.
- Thermal equilibrium is assumed at each temperature from 0 to 95 °C, which approximates slow cooling.
- Where helices overlap near a branch point, shortened variants are added so that branch-point shifts and flap equilibration are represented.
- Each intermolecular helix pays an initiation penalty. A helix that closes a ring inside a complex pays a loop penalty: internal loop or bulge between two strands, multibranch loop for three or more.

### Limitations

- Kinetic traps (fast cooling, high concentration) are not modelled.
- Dangling ends, coaxial stacking at nicks and junctions, pseudoknots and G-quadruplexes are not included. As a result, junctions such as HJs may come out somewhat less stable than they are, and short helices (≤5 bp) near branch points may be over-estimated; those are labelled as approximate.
- The multibranch-loop penalty, including how unpaired bases on the ring are counted, is an approximation.
- Confirm final designs with a dedicated tool such as NUPACK and with native PAGE.

## Parameter sources

The values were checked against the tables shipped with Primer3 (`src/primer3_config/`) and ViennaRNA (`misc/dna_mathews2004.par`).

- WC nearest neighbours, initiation, terminal AT, salt correction: SantaLucia J Jr. (1998) *Proc Natl Acad Sci USA* 95:1460–1465. doi:10.1073/pnas.95.4.1460
- Hairpin, internal and bulge loops: SantaLucia J Jr, Hicks D. (2004) *Annu Rev Biophys Biomol Struct* 33:415–440. doi:10.1146/annurev.biophys.32.110601.141800
- Single mismatches:
  - Allawi HT, SantaLucia J Jr. (1997) *Biochemistry* 36:10581–10594 (G·T)
  - (1998) *Biochemistry* 37:2170–2179 (G·A)
  - (1998) *Biochemistry* 37:9435–9444 (A·C)
  - (1998) *Nucleic Acids Res* 26:2694–2701 (C·T)
- Mg²⁺ to Na⁺ equivalence ([Na⁺] + 120√[Mg²⁺]): von Ahsen N, Wittwer CT, Schütz E. (2001) *Clin Chem* 47:1956–1961
- Multibranch loop (ΔG37 = 3.0 + 0.2·branches + 0.2·unpaired, ΔH = 9.0 kcal/mol): ViennaRNA Package `misc/dna_mathews2004.par`; Lorenz R et al. (2011) *Algorithms Mol Biol* 6:26. doi:10.1186/1748-7188-6-26
- Multistrand partition functions and equilibrium: Dirks RM, Bois JS, Schaeffer JM, Winfree E, Pierce NA. (2007) *SIAM Rev* 49:65–88
- Immobile junction design: Seeman NC. (1982) *J Theor Biol* 99:237–247

## Default sequences

The four default strands form a test Holliday junction with four 15-bp arms. At 25 °C, 1 µM each and 50 mM Na⁺, the tool predicts a 99.9% yield with no warnings.
