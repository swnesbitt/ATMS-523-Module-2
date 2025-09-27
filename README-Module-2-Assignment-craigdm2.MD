# Module 2 - dask & xarray Assignment (craigdm2)

This notebook uses xarray + dask to analyze ERA5 precipitation near Nantucket, MA. It build a daily precipitation time series from a 5×5 box for the year range 2001–2010. It then computes the 95th percentile of daily precipitation and plots a CDF. It makes two Cartopy maps over a 40×40 box centered on the city. The first is the composite mean precipitation on 95th-percentile days (2001–2010).The second is the anomaly relative to the 1981–2010 daily mean.

If you would like to change the city, you can change the following lines:
lat = <city_lat>
lon = <city_lon> + 360  # convert -180 to +180 to 0 to 360 used by ERA5

required packages:
conda install -c conda-forge xarray dask distributed pandas numpy matplotlib cartopy gcsfs zarr


# Data Sources 
This script makes use of the ARCO ERA5 datasets. This dataset can be accessed at: gs://gcp-public-data-arco-era5/ar/full_37-1h-0p25deg-chunk-1.zarr-v3
 (No DOI)

Carver, Robert W, and Merose, Alex. (2023):
ARCO-ERA5: An Analysis-Ready Cloud-Optimized Reanalysis Dataset.
22nd Conf. on AI for Env. Science, Denver, CO, Amer. Meteo. Soc, 4A.1,
https://ams.confex.com/ams/103ANNUAL/meetingapp.cgi/Paper/415842

Hersbach, H., Bell, B., Berrisford, P., Hirahara, S., Horányi, A., 
Muñoz‐Sabater, J., Nicolas, J., Peubey, C., Radu, R., Schepers, D., 
Simmons, A., Soci, C., Abdalla, S., Abellan, X., Balsamo, G., 
Bechtold, P., Biavati, G., Bidlot, J., Bonavita, M., De Chiara, G., 
Dahlgren, P., Dee, D., Diamantakis, M., Dragani, R., Flemming, J., 
Forbes, R., Fuentes, M., Geer, A., Haimberger, L., Healy, S., 
Hogan, R.J., Hólm, E., Janisková, M., Keeley, S., Laloyaux, P., 
Lopez, P., Lupu, C., Radnoti, G., de Rosnay, P., Rozum, I., Vamborg, F.,
Villaume, S., Thépaut, J-N. (2017): Complete ERA5: Fifth generation of 
ECMWF atmospheric reanalyses of the global climate. Copernicus Climate 
Change Service (C3S) Data Store (CDS). (Accessed on DD-MM-YYYY)

Hersbach et al, (2017) was downloaded from the Copernicus Climate Change 
Service (C3S) Climate Data Store. We thank C3S for allowing us to 
redistribute the data.

The results contain modified Copernicus Climate Change Service 
information 2022. Neither the European Commission nor ECMWF is 
responsible for any use that may be made of the Copernicus information 
or data it contains.