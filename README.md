# Customer Segmentation Dashboard

## What This Is    
My Streamlit app for customer segmentation using clustering algorithms. I built this to make customer analytics more accessible - just upload your data and get instant insights.

## What It Does
- **Clustering Methods**: I've implemented KMeans, Agglomerative Clustering, and Gaussian Mixture Models
- **Visualizations**: I made PCA plots (2D & 3D), distribution charts, and interactive pair plots
- **Data Handling**: You can upload your CSV and download the clustered results
- **Metrics**: I included silhouette scoring to check clustering quality

## How to Run It
1. Make sure you have the packages:
```bash
pip install streamlit pandas matplotlib seaborn scikit-learn
```

2. Run my app:
```bash
streamlit run app2.py
```

## How I Use It
1. I upload my customer data CSV through the sidebar
2. I pick a clustering method that fits my data:
   - **KMeans** when I want simple, fast clustering
   - **Agglomerative** when I want hierarchical relationships
   - **Gaussian Mixture** when I suspect overlapping segments
3. I tweak the cluster count until the segments make sense
4. I explore the tabs to understand my customer groups:
   - **PCA Visualizations** show me how separated the clusters are
   - **Distribution** tells me segment sizes
   - **Elbow Method** helps me find the right k for KMeans
   - **Pair Plot** reveals feature relationships
5. I download the labeled data for further analysis

## What Works Best
- I find that numeric customer data works best (purchase frequency, spending, etc.)
- The app automatically scales your features
- For large datasets, I sample 500 points for the pair plot to keep it fast
- The silhouette score gives me a quick quality check

## Why I Built It
I wanted a simple way to segment customers without coding from scratch each time. This lets me focus on interpreting results rather than setting up the analysis.

The interface is straightforward - upload, click, explore. No complex setup needed.
