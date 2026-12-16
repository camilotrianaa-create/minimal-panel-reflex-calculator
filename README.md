# Reflex sequencing calculator for a minimal gene panel

Browser calculator for the frozen reflex model of the study A Minimal Essential Gene Panel for Precision Oncology.

Open the calculator: https://camilotrianaa-create.github.io/minimal-panel-reflex-calculator/

## What it does

Given the result of a 13-gene tumour panel plus ten sentinel genes, the model estimates whether the patient has an actionable finding that the panel cannot see, either a label-defined alteration in a gene outside the panel or a tumour mutational burden of 13 mutations per megabase or more, and applies the frozen escalation threshold of 0.105.

Panel genes: PIK3CA, EGFR, BRAF, KRAS, IDH1, FGFR3, PTEN, AKT1, RET, MET, BRCA2, ESR1, ALK.

Sentinel genes: TP53, POLE, MSH2, MSH6, MLH1, PMS2, ARID1A, KMT2D, NF1, PTCH1.

The page is a single file, index.html, that runs entirely in the browser and sends no data. On loading it re-checks 80 reference cases against the output of the original scikit-learn model and reports the result on the page.

## Scope and limits

For research and education only. This is not a medical device, has not been evaluated prospectively, and must not be used on its own to decide testing or treatment for a patient.

In external validation in 4,720 tumour-normal patients from AACR Project GENIE, excluding the deriving centre, the area under the curve was 0.935, but the model over-predicted risk, with an observed-to-expected ratio of 0.66, and nearly all of its gain came from predicting high tumour mutational burden. The score is not a calibrated probability.

## Provenance

Protocol, frozen panels and frozen model files with SHA-256 checksums were registered before external validation: https://doi.org/10.17605/OSF.IO/G87NP

The model was derived from MSK-IMPACT data distributed through cBioPortal under a non-commercial licence and validated in AACR Project GENIE 19.0-public. It is shared for non-commercial research use.

## Contact

For local recalibration, validation in another population, or adaptation to a different gene panel: Ivan Camilo Triana Avellaneda, MD, Fundacion Valle del Lili, Cali, Colombia, camilotrianaa@gmail.com
