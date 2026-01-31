# Hebei County NDVI Calculator (GEE Web App)
A cloud-based web application built with Google Earth Engine (GEE) to calculate, visualize, and export NDVI for counties in Hebei Province, China. This project follows the same workflow as the Melbourne SA2 NDVI project for the GEOM2138/2151 course.

## 🎯 Features
- **Interactive Two-Level Selection**: Choose from cities and counties to target specific areas.
- **Real-Time NDVI Calculation**: Uses Sentinel-2 Surface Reflectance data (10m resolution) for accurate vegetation analysis.
- **Visualization**: Yellow county boundaries, true-color imagery, and NDVI layer with a color gradient (brown to green).
- **Result Export**: Export NDVI as GeoTIFF (image) or CSV (statistics) to Google Drive.
- **Error Handling**: Robust validation and friendly error messages for smooth user experience.

## 🌐 Access the App
[Hebei County NDVI Calculator](https://my-project-2616-1226.projects.earthengine.app/view/hebei)

## 📊 Example Result
<img width="3000" height="1917" alt="image" src="https://github.com/user-attachments/assets/40654380-658c-46dd-8c79-1b17989dec5f" />
*(上传你的应用截图后，替换此链接即可)*

## 🛠️ GEE Code Snapshot
[View Full GEE Code](https://code.earthengine.google.com/45a14432eb88a8a79a8b1ce343c2f30d)

## 📁 Data Sources
1. **Vector Boundary**: Hebei County Administrative Boundaries (WGS84, UTF-8 encoded)
2. **Satellite Data**: Sentinel-2 Surface Reflectance (`COPERNICUS/S2_SR_HARMONIZED`)

## 📝 Usage Steps
1. Open the [App Link](https://my-project-2616-1226.projects.earthengine.app/view/hebei).
2. Select a city (e.g., `保定市`) and a county (e.g., `南市区`).
3. Click `计算县级NDVI` to run the analysis.
4. Export results using `导出NDVI影像 (GeoTIFF)` or `导出NDVI统计 (CSV)`.
5. Check your Google Drive for exported files (stored in `GEE_HEBEI_NDVI` folder).

## 📚 Reference
- [Google Earth Engine Documentation](https://developers.google.com/earth-engine)
- GEOM2138/2151 Cloud-based open-source GIS (Week 4 GEE Web Application)

## 🤝 Contributing
Feel free to fork this repository and submit pull requests to improve the tool.
