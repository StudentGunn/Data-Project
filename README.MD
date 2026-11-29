#Project Overview

This is my Data Mining final project. I am using a Steam Store games dataset by Martin Bustos to look at what characteristics are associated with player attention on Steam.

For this project, I define a game as **Popular** if it is in the top 10% of a combined score made from its percentile ranks for peak concurrent players (Peak CCU), positive reviews, and the midpoint of its estimated owner range. This is a working definition for the analysis, not a universal definition of popularity.

*Research question: Which characteristics are associated with player attention for games listed on Steam?

#Project Focus

The project goes through data understanding, data-quality checks, cleaning and preprocessing, exploratory analysis, pattern discovery, and evaluation. I use association rules, k-means clustering, and anomaly detection to look at different patterns in the data. I also check how some results change when I change the popularity cutoff or the method settings.

My first questions were broader: what makes a Steam game popular, which genres are popular, what attributes stand out, and how do popular and less popular games compare? I narrowed those questions to the research question above so I could define what I mean by popularity and analyze it consistently.

The results show associations in this dataset. They do not prove that a particular feature causes a game to become popular or predict commercial success.

#Project Files

- SteamGames.csv - the original Steam Store dataset.
- CleanSteamGames.csv - the cleaned dataset used for the analysis (125,744 rows and 29 columns).
- FinalProject.ipynb - the notebook with the data checks, analysis, methods, evaluation, and conclusions.
- README.MD - this project overview.

#Project Goals

- Describe the data objects, attributes, and unit of analysis.
- Check data quality and explain the cleaning choices.
- Use exploratory analysis to understand the data and look for patterns.
- Apply and evaluate at least three different data-mining methods.
- Explain what the results do and do not tell us.



#How to install

You need Python installed to run the notebook. Open a terminal in the project folder, where requirements.txt` is located, and create a virtual environment:

*Windows (PowerShell):

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

*macOS/Linux:

`bash
python3 -m venv .venv
source .venv/bin/activate

Then install the project packages:

`bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
`

#How to recreate the Jupyter Notebook analysis

Keep SteamGames.csv in the project folder beside FinalProject.ipynb. The notebook reads this original dataset, creates or overwrites CleanSteamGames.csv, and uses the cleaned file in later analysis steps.

1. Start Jupyter from the project folder:

   `bash
   python -m jupyter notebook
   `

2. Open FinalProject.ipynb.
3. Run all cells from top to bottom so the data is loaded and prepared before the analysis cells use it.

In VS Code, open the project folder and notebook, select the .venv Python environment as the notebook kernel, and choose Run All.
