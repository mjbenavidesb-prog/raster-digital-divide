# Brecha Digital Territorial — Cusco, Perú

Análisis geoespacial de la brecha digital en la región de Cusco cruzando datos de luces nocturnas NASA VNL 2025 con cobertura de red móvil.

## Datos de entrada

| Archivo | Descripción | Fuente |
|---|---|---|
| `VNL_cusco_2025.tif` | Luces nocturnas (nW/cm²/sr) | NASA Black Marble VNL 2025 |
| `kernel_cobmovil2019_50m.tif` | Kernel de cobertura móvil a 50 m | OSIPTEL 2019 |

> Los archivos de datos no están en el repositorio (ver `.gitignore`). Descargarlos por separado.

## Pipeline

1. Carga de rasters e inspección de CRS
2. Reproyección a UTM Zona 19S (EPSG:32719) y alineación de grillas a 100 m
3. Normalización percentil (p2–p98) → rasters `vnl_norm.tif` y `conn_norm.tif`
4. Cómputo del Índice de Brecha Digital (IBD) y clasificación en 4 categorías
5. Cuatro mapas temáticos + análisis estadístico + dashboard compuesto

## Estructura

```
raster-digital-divide/
├── data/                          # Rasters de entrada (no versionados)
├── notebooks/
│   └── digital_divide_cusco.ipynb
├── output/                        # Rasters y figuras generadas
├── README.md
└── requirements.txt
```

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

Abrir y ejecutar `notebooks/digital_divide_cusco.ipynb` de arriba a abajo.

## Salidas

| Archivo | Descripción |
|---|---|
| `output/vnl_norm.tif` | Luces nocturnas normalizadas (0–1) |
| `output/conn_norm.tif` | Cobertura móvil normalizada (0–1) |
| `output/ibd_brecha_digital.tif` | Índice de Brecha Digital continuo |
| `output/clasificacion_brecha.tif` | Clasificación en 4 categorías |
| `output/dashboard_brecha_digital.png` | Dashboard compuesto (4 mapas) |
