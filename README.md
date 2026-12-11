# Estymacja map głębi (Monocular Depth Estimation) i rekonstrukcja chmur punktów 3D

Projekt zaliczeniowy obejmujący generowanie map głębi przy użyciu sieci neuronowych, ilościową ewaluację względem map *Ground Truth* (w tym wykresy **ECDF** i metryki dokładności) oraz rekonstrukcję i ocenę chmur punktów 3D.

## Zakres projektu

- **3 sieci neuronowe** (porównanie modeli relatywnych i metrycznego):
  1. `depth-anything/Depth-Anything-V2-Small-hf` (głębia względna — DINOv2 + DPT)
  2. `Intel/dpt-hybrid-midas` (głębia względna — MiDaS 3.0 / ViT-Hybrid)
  3. `depth-anything/Depth-Anything-V2-Metric-Indoor-Small-hf` (głębia metryczna w metrach)
- **Zbiór danych:** strumieniowe pobieranie próbek z benchmarku **NYU Depth V2** (`jagennath-hari/nyuv2`) lub obsługa własnych danych lokalnych (`data/rgb/` + `data/gt_depth/`).
- **Ewaluacja 2D:** metryki `AbsRel`, `SqRel`, `RMSE`, `RMSE_log`, `MAE`, `SILog`, $\delta_1, \delta_2, \delta_3$, czas inferencji [ms] / FPS, **wykresy ECDF**, analiza błędu w funkcji odległości od kamery oraz wykres Pareto (dokładność vs szybkość).
- **Rekonstrukcja i ewaluacja 3D:** projekcja wsteczna 2D $\rightarrow$ 3D, zapis chmur do formatu `.ply`, interaktywne wizualizacje 3D (`Plotly` + eksport `.html`) oraz metryki **Chamfer Distance** i **F-Score @ 0.10 m / 0.25 m**.

## Struktura repozytorium

```text
.
├── depth_estimation_project.ipynb   # Główny notatnik z kompletnym kodem i wizualizacjami
├── requirements.txt                 # Lista zależności Python (do instalacji w venv)
├── README.md                        # Instrukcja uruchomienia i opis projektu
├── .gitignore                       # Wykluczenia dla repozytorium Git
└── results/                         # Generowane automatycznie wyniki (wykresy, tabele CSV, chmury .ply)
```

## Instrukcja uruchomienia (środowisko `venv`)

Wymagany jest **Python 3.10 lub 3.11** (zalecane dla pełnej kompatybilności z `open3d` i `torch`).

### 1. Sklonowanie repozytorium
```bash
git clone <URL_TWOJEGO_REPOZYTORIUM>
cd <NAZWA_FOLDERU_REPOZYTORIUM>
```

### 2. Utworzenie i aktywacja środowiska wirtualnego (`venv`)

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalacja zależności
```bash
pip install --upgrade pip
pip install -r requirements.txt
```
> **Uwaga (GPU NVIDIA):** Jeśli chcesz uruchomić obliczenia na karcie graficznej CUDA, zainstaluj wcześniej odpowiednią wersję PyTorch ze strony [pytorch.org](https://pytorch.org/get-started/locally/). Notatnik automatycznie wykrywa CUDA, Apple MPS lub CPU.

### 4. Uruchomienie notatnika Jupyter
```bash
jupyter notebook depth_estimation_project.ipynb
```
Następnie w interfejsie Jupyter wybierz **Kernel -> Restart & Run All**.

## Uruchomienie na własnych danych (opcjonalnie)

1. Utwórz katalogi `data/rgb/` oraz `data/gt_depth/`.
2. Umieść obrazy RGB (`.png` / `.jpg`) i odpowiadające im mapy głębi o takich samych nazwach (`.png` 16-bit, `.tiff` lub `.npy`).
3. W sekcji **1** notatnika zmień `DATA_SOURCE = "local"` i dostosuj parametry kamery (`CAMERA_INTRINSICS_640x480`).
