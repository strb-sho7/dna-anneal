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

1. **Enter strands**: give each strand's sequence (5'→3') and its concentration (µM).
2. **Detect annealing regions**: press "★ 自動検出" (auto-detect), then "Apply" the pairings you intend. The applied set becomes the *designed structure*.
3. **Draw**: choose a shape (auto, dsDNA, Flap, HJ, …), then zoom or rotate as needed. Bases are shown as letters, each strand as a continuous coloured band running 5′→3′, and unpaired bases as faint letters. After a prediction (step 4), three things are overlaid on the figure (toggle with "予測を重ねる"):
   - arm formation badges (green ≥90%, orange 60–90%, red <60%; arms below 90% also get their base-pair lines in that colour)
   - ⇄ on mobile branch points
   - red dashed boxes around competing pairings
4. **Predict annealing**: set Na⁺ / Mg²⁺ and the working temperature, then press "▶ アニーリングを予測" (predict). The results are:
   - **Design yield**: the percentage of fully formed designed structure
   - **Per-arm table**: fraction formed, ΔG, isolated Tm, and T50 in context
   - **Design checks**: ✗ for problems, ⚠ for warnings, ✓ when nothing is found
   - **Cooling curves**: the fraction of each arm and each complex versus temperature
   - A button that sends the predicted structure to the drawing panel.

If nothing is applied, the tool predicts and shows the most stable structure.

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
