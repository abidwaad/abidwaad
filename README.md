# Hi, I'm Waad Abid 👋

**Engineering student in Geo-resources & Environment** at ENIS (National School of Engineers of Sfax), Tunisia.
I work at the meeting point of **geophysics, GIS and data**: turning measurements from the ground into models people can use.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-waad--abid-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/waad-abid-7062aa456)

---

## 🌍 What I do

- **Seismic interpretation**: horizon picking, fault interpretation and seismic attributes on a Gulf of Gabès reservoir (Petrel).
- **Electrical prospecting**: field acquisition, processing and inversion of VES (SEV) and ERT data for subsurface characterization and groundwater exploration.
- **GIS & mapping**: ArcGIS, QGIS, IDRISI.
- **Environment**: industrial and agricultural pollution, and the green hydrogen energy transition.

## 🔬 Field experience

| Where | What I worked on |
|---|---|
| **ETAP** (internship) | Geophysical study and seismic interpretation of the Zebbag reservoir, Gulf of Gabès |
| **GEOPLUS** (internship) | VES and ERT acquisition, processing and interpretation; input to a drilling recommendation |

## 🧰 Toolbox

![Python](https://img.shields.io/badge/Python-basics-3776AB?logo=python&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-589632?logo=qgis&logoColor=white)
![ArcGIS](https://img.shields.io/badge/ArcGIS-2C7AC3?logo=arcgis&logoColor=white)
![AutoCAD](https://img.shields.io/badge/AutoCAD-E51050?logo=autodesk&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)

Also: Petrel · IDRISI · Procys · RES2DINV · IPI2Win

## 📐 The physics I use every week

For a Schlumberger VES, apparent resistivity is computed from the injected current and the measured potential:

$$\rho_a = K \,\frac{\Delta V}{I}, \qquad K = \pi\,\frac{(AB/2)^2-(MN/2)^2}{MN}$$

```python
import numpy as np

def schlumberger_rho_a(ab_half, mn, delta_v, current):
    """Apparent resistivity (ohm.m) for a Schlumberger array.
    ab_half: AB/2 (m), mn: MN (m), delta_v: volts, current: amperes"""
    k = np.pi * (ab_half**2 - (mn / 2)**2) / mn
    return k * delta_v / current
```

## 🚧 Building in public: what's coming

I'm just starting my GitHub, so my repositories will appear here step by step. All of them will use **open or synthetic data**, never confidential client data.

- [ ] `ves-toolkit`: plot bilogarithmic VES curves and fit simple layered models in Python
- [ ] `seismic-attributes`: instantaneous phase and cosine phase on synthetic traces (Hilbert transform)
- [ ] `gis-pollution-mapping`: a QGIS workflow on open environmental data
- [ ] `geoscience-notes`: short, clear notes on geophysical methods (VES, ERT, seismic)

## 🎯 Currently

- Finishing my engineering cycle in Geo-resources & Environment
- Learning Python for geoscience data processing
- Looking for opportunities in **geophysics, hydrogeology, natural resource exploration and environment**

## 📫 Let's connect

LinkedIn: [waad-abid](https://www.linkedin.com/in/waad-abid-7062aa456)

*"The ground tells a story. Geophysics is how I learn to read it."*
