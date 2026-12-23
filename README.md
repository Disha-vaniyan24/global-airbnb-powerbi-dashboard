# Global Airbnb Performance Dashboard

An interactive **3-page Power BI dashboard** (Overview, Ratings, and Reviews) built to analyze global Airbnb listing performance, host trust signals, and seasonal review trends across major cities.

## Dashboard Previews

## Dashboard Previews

### 1. Overview
![Global Airbnb Dashboard - Overview](1_Overview.png)

### 2. Ratings
![Global Airbnb Dashboard - Ratings](2_Ratings.png)

### 3. Reviews
![Global Airbnb Dashboard - Reviews](3_Reviews.png)

## Key Insights
* **66.9% of hosts** are fully verified (profile picture + government ID).
* **98.8% of reviewers** submit 3 or fewer reviews, highlighting the predominance of casual/one-time travelers.
* Review volume peaks between **April and August** in Paris and Rome, informing host onboarding and seasonal demand strategies.

## Technical Highlights
* Engineered custom **DAX measures and calculated columns** (`% of Monthly Reviews` using `DIVIDE` and `ALLSELECTED`, `Hosts %`, and cumulative review frequency).
* Implemented chronological **`Review Month` sorting** to accurately visualize seasonal trends across cities.
* Designed clean, executive-ready data visuals including KPI cards, ribbon charts, and percentage callouts.
