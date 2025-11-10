# Premier League Team of the Season - Bayesian Inference Model

A data-driven approach to selecting the Premier League Team of the Season using Bayesian inference and statistical modeling.

## Overview

This project uses Bayesian statistical methods to determine the Premier League Team of the Season by combining two key factors:

1. **Positional Performance**: How well a player performs relative to others in their position
2. **Team Contribution**: How much a player contributes to their team's success

The final rankings combine both metrics with a weighted approach (60% positional performance, 40% team contribution) to identify the truly best players in the league.

## Methodology

### 1. Position-Specific Evaluation

Players are evaluated against position-specific priors using Bayesian inference:

- **Goalkeepers (GK)**: Saves, save percentage, clean sheets, post-shot xG
- **Defenders (DF)**: Tackles, interceptions, blocks, clearances, aerial wins
- **Midfielders (MF)**: Passes completed, progressive passes, key passes, tackles
- **Forwards (FW)**: Goals, assists, shots on target, xG, xA

### 2. Team Contribution Analysis

Using PyMC Bayesian regression to model the correlation between:
- Individual player performance metrics
- Team match results (wins/draws/losses)

This quantifies how much each player contributes to their team's success.

### 3. Combined Ranking

```
Overall Score = (0.6 × Positional Score) + (0.4 × Team Contribution Score)
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/michaelpaglia/premier-league-tots.git
cd premier-league-tots
```

2. Create and activate a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook prem-tots.ipynb
```

2. Run the cells sequentially to:
   - Generate an FBRef API key
   - Fetch Premier League player data
   - Build Bayesian models
   - Generate Team of the Season rankings

## Data Source

This project uses the [FBRef API](https://fbrapi.com/) to fetch comprehensive football statistics from FBref.com.

### API Rate Limiting
- The API is limited to one request every 3 seconds
- Please respect these limits to avoid being blocked

## Dependencies

- **PyMC** (>=5.10.0) - Probabilistic programming and Bayesian modeling
- **ArviZ** (>=0.17.0) - Exploratory analysis of Bayesian models
- **pandas** (>=2.0.0) - Data manipulation and analysis
- **NumPy** (>=1.24.0) - Numerical computing
- **SciPy** (>=1.11.0) - Scientific computing and statistics
- **Matplotlib** (>=3.7.0) - Data visualization
- **Seaborn** (>=0.12.0) - Statistical data visualization
- **Jupyter** - Interactive notebook environment

## Project Structure

```
premier-league-tots/
├── prem-tots.ipynb          # Main Jupyter notebook with full analysis
├── requirements.txt         # Python dependencies
├── README.md               # This file
└── .gitignore             # Git ignore rules
```

## Results

The notebook generates:
- Positional performance scores for all players
- Team contribution scores based on Bayesian regression
- Combined overall rankings
- Visualizations comparing top players by position
- Final Team of the Season (Best XI)

## Contributing

Contributions are welcome! Feel free to:
- Open issues for bugs or feature requests
- Submit pull requests with improvements
- Suggest different weighting schemes or metrics

## License

MIT License - feel free to use this code for your own analysis!

## Acknowledgments

- FBRef and StatsBomb for providing comprehensive football statistics
- The PyMC development team for the excellent Bayesian modeling framework
- The football analytics community for inspiration

## Future Enhancements

Potential improvements:
- Add historical season comparisons
- Implement different formation options (4-3-3, 4-4-2, 3-5-2, etc.)
- Include player injury/availability data
- Add market value analysis
- Expand to other leagues (La Liga, Bundesliga, Serie A, etc.)
