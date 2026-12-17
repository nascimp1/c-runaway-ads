# Enslaved Men and Women in South Carolina Runaway Ads, 1820–1839

This project uses the [Freedom on the Move](https://freedomonthemove.org) database of runaway advertisements to test and expand Stephanie M. H. Camp's argument in "'I Could Not Stay There': Enslaved Women, Truancy, and the Geography of Everyday Forms of Resistance in the Antebellum Plantation South" (*Slavery & Abolition*, 2002).

## What's in this repository

| File | What it is |
|---|---|
| `FinalProjectDraftIII.ipynb` | The full analysis |
| `SC Runaway Ads 1820-1839.html` | The same project as a web page (opens in any browser) |
| `requirements.txt` | The Python packages the notebook needs |
| `AI_DISCLOSURE.md` | How AI was used |

## How to reproduce the analysis

1. **Clone this repository**
   ```
   git clone https://github.com/YOUR-USERNAME/sc-runaway-ads.git
   cd sc-runaway-ads
   ```
2. **Download the data.** The dataset is not included here. Download the flattened dataset (`FOTM-Dataset-Full-Flattened.csv`) from [Freedom on the Move](https://freedomonthemove.org) and put the CSV in this folder next to the notebook on your computer.
3. **Install this package**
   ```
   pip install -r requirements.txt
   ```
4. **Run the notebook.** Open `FinalProjectDraftIII.ipynb` in Jupyter and choose **Kernel → Restart & Run All**. The cells run from top to bottom: setup, loading, cleaning, removing reprints, keyword patterns, then the findings.





