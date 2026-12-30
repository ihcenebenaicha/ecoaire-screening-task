# EcoAIRE Screening Task

**Application URL**

https://ihcenebenaicha.github.io/ecoaire-screening-task/

## 1. Selected hypothesis

**Invasional Meltdown Hypothesis (IMH)**

> The presence of non-native species in an ecosystem facilitates invasion by additional species, increasing their likelihood of survival or ecological impact.

[Hi Knowledge Invasion Biology Hypothesis Network](https://www.hi-knowledge.org/tools/hypothesis-networks)

## 2. Selected publications

1. **Brandner et al. (2013)**<br>
   [Comparative feeding ecology of invasive Ponto-Caspian gobies](https://doi.org/10.1007/s10750-012-1349-9). *Hydrobiologia*, 703, 113–131.

2. **Błońska et al. (2015)**<br>
   [Feeding preferences of an invasive Ponto-Caspian goby for native and non-native gammarid prey](https://doi.org/10.1111/fwb.12647). *Freshwater Biology*, 60, 2187–2195.

3. **Beggel et al. (2016)**<br>
   [Synergistic impacts by an invasive amphipod and an invasive fish explain native gammarid extinction](https://doi.org/10.1186/s12898-016-0088-6). *BMC Ecology*, 16, 32.

## 3. Methodology

### 3.1. Scientific methodology

#### 3.1.1. Selection rationale

**Choice of hypothesis:** I chose invasional meltdown for its relevance to EcoAIRE’s goal of structuring and comparing scientific knowledge. Its scope spans invasion success and ecological impact, helping distinguish differences in meaning from differences in measurement. The [Hi Knowledge workbook](https://v2020.hi-knowledge.org/invasion-biology/excel/Hi-K_Invasional_meltdown.xlsx) lists 47 freshwater entries.

**Choice of publications:** Only three of the 21 European freshwater entries explicitly list both gobies and gammarids as invaders. I chose these studies because they share a predator–prey system yet differ in what they measure. I compared field observations of diet with laboratory tests of growth and predation risk. This comparison shows how the interpretation of invasional meltdown changes when the focus shifts from benefits for invasive gobies to harm to native prey.

#### 3.1.2. Information extraction and analysis

I checked the initial AI-assisted H–O–C–E extraction against the papers and linked each item to its source. I kept Hi Knowledge and [ORKG](https://orkg.org/comparisons/R2003304) annotations separate from the authors’ conclusions and my interpretations.

#### 3.1.3. Information organization and visualization

Each vertex represents a publication. Each edge opens a comparison.

| Pair | What the comparison reveals |
| --- | --- |
| Brandner ↔ Błońska | **Measurement and context:** Field diets relative to prey availability versus controlled tests of preference and growth. |
| Błońska ↔ Beggel | **Meaning:** Both recorded greater consumption of native prey. Błońska examined predator growth and Beggel examined native prey vulnerability. |
| Brandner ↔ Beggel | **Same label, different claims:** Both are coded *Supported*. Brandner examined food resources for gobies and Beggel examined impacts on native prey. |

- **Source traceability:** Each reference opens the highlighted text, figure or table in the paper.
- **Guided exploration:** A five-step tour helps first-time visitors navigate the app.
- **Tabular view:** Compare H–O–C–E entries for two or three studies side by side.
- **Data export:** Download an Excel-compatible CSV with references and passage links.

##### Explore

Select a study for its analysis or a connection to compare two studies.

| **Study map** view | **H–O–C–E analysis** view |
| --- | --- |
| ![Triangle linking the three studies and their comparisons](docs/explore.jpg) | ![Four panels surrounding the Brandner study card](docs/study.jpg) |
| **Pairwise comparison** view | **PDF reader** view |
| ![Comparison of predator growth and native prey vulnerability](docs/compare.jpg) | ![The reader highlights the alternative explanation on page 15 of Brandner](docs/reader.jpg) |

##### Evidence

The matrix links five claims to the papers’ questions and findings.

| **Claim matrix** view | **Study results** view |
| --- | --- |
| ![Five claims assessed across three studies](docs/matrix.jpg) | ![Native prey eaten in mixed and native-only tanks with and without shelter](docs/evidence.jpg) |

### 3.2. Technical methodology

#### 3.2.1. Application architecture

GitHub Pages serves the HTML, CSS and JavaScript. The browser builds the interface from seven [JSON files](data/).

![Architecture from GitHub Pages to the interactive interface. The dashed amber box separates offline PDF preparation from browser execution.](docs/architecture.svg)

#### 3.2.2. Source traceability

I used [Python and PyMuPDF](scripts/locate.py) offline to locate the [selected passages](scripts/anchors.json). The PDF.js reader uses [coordinates](data/passages.json) expressed as percentages of page dimensions to keep highlights aligned during zoom.

## 4. AI assistance and attribution

- I used Claude Opus 5.5 to review the three papers and perform the initial H–O–C–E extraction for each. 
- I also used the same model for coding assistance.


I developed and tested the application locally, then deployed it using GitHub Pages.
