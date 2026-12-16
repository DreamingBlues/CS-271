# Hyperspectral Land-Cover Classification

## Data

**Hyperspectral Dataset (SA1_K4)**
- HySpex imagery, 430 spectral bands, 1 m spatial resolution.
- Available upon request from Dominik Kopeć (dominik.kopec@biol.uni.lodz.pl).
- Associated publication: https://doi.org/10.1038/s41598-023-31705-6

**Dynamic World**
- 2017 land-cover classification, 10 m spatial resolution.
- Available through Google Earth Engine: https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1

## Requirements

- Python 3
- Jupyter Notebook
- CUDA-compatible GPU recommended

## Dependencies

- NumPy
- Pandas
- Matplotlib
- Rasterio
- Zarr
- SciPy
- Scikit-learn
- PyTorch
- IPython

Install dependencies:

```bash
pip install numpy pandas matplotlib rasterio zarr scipy scikit-learn torch ipython jupyter
```

Update the dataset paths in the notebook configuration cell before running. For GPU acceleration, install the CUDA-compatible version of PyTorch.