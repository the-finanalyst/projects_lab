## Gendata End of Module Capstone Project
## AgriMargin Shield:Farm to Market Price Volatility & Margin Protection
### Problem Statement
Agri MSMEs & SMEs in Kenya operate between volatile wholesale markets and price-sensitive retail consumers. Seasonal harvest shifts, input costs and weather disruptions frequently cause wholesale commodity prices to surge faster than retail prices can adjust. Without real-time cross-county price visibility, commercial buyers suffer severe wholesale-to-retail margin compression, missing opportunities to source from lower-cost counties, alternative markets or adjust pricing before profits erode.

### Project Objectives
- Standardize or converting Kaggle's Kenyan food price dataset across different units and split records into distinct costs & revenues.        
- Quantify and track how price spikes compress wholesale-to-retail gross margins in major market hubs e.g. Nairobi.
- Identify & pinpoint alternative markets or counties offering the lowest wholesale prices during regional supply shocks.
- Develop an interactive Tableau dashboard that lets commercial players including financial & procurement officers simulate sourcing alternatives & retail price overview scenarios in real time.

### Proposed Solution
AgriMargin Shield uses market data derived from the Kaggle Kenya Food Prices dataset which i will use as follows;
1. Data Preparation using Power Query. This will involve data cleaning & units of measure standardization.
2. Joining the dataset with SQL & Application of window functions to compute gross margin %, cheapest alternative sourcing county etc.
3. Interactive Visualization using Tableau to build an interactive dashboard for the commercial players to diagnose margin erosion and test recovery levers without external assumptions.

### Proposed Application Functionalities
- Key Perfomance Indicators showing variables such as Average Costs, Gross Margins % etc.
- Interactive Kenya County Price Map displaying county prices such that selecting any county filters margin trends and sourcing comparisons.
- Chart visuals showcasing contrast between rising wholesale costs against shrinking retail gross margin percentages over time.
- Use of Parameters e.g one that recalculates gross margins if one shifts procurement from a local market to the lowest cost market in a different County identified by the analysis.
-Additional interactivitysuch that hovering over any commodity or month reveals bar chart ranking the top 3 cheapest wholesale counties alongside the destination retail price etc
