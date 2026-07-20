# Gdansk Airport (EPGD) Flight Delay Predictor

System analizy i predykcji opóźnień lotniczych dla Portu Lotniczego im. Lecha Wałęsy w Gdańsku (EPGD / GDN) z wykorzystaniem danych meteorologicznych oraz operacyjnych.

---

##  Cel Projektu
Projekt stanowi praktyczną część pracy inżynierskiej. Jego celem jest zbadanie wpływu warunków pogodowych (wiatr, opady, widzialność) oraz czynniki operacyjnych (czas turnaroundu) na powstawanie opóźnień rejsów lotniczych, a następnie budowa modeli uczenia maszynowego prognozujących opóźnienia w czasie rzeczywistym.

---

## Wykorzystywane Technologie
* **Język:** Python
* **Analiza i obróbka danych:** Pandas, NumPy
* **Pobieranie danych:** Requests (API Open-Meteo)
* **Uczenie Maszynowe:** Scikit-learn (Regresja Wieloraka)
* **Środowisko:** Visual Studio Code / Jupyter Notebook

---

## Aktualny Status Projektu
- [x] Konfiguracja środowiska i integracja z API pogodowym dla Gdańska (EPGD)
- [x] Budowa wstępnego modelu regresji wielorakiej (Proof of Concept)
- [ ] Integracja z historyczną bazą danych o lotach (2019-2022)
- [ ] Porównanie modeli ML (XGBoost, Random Forest) i ewaluacja (MAE, RMSE, R²)
- [ ] Stworzenie interaktywnej aplikacji w Streamlit
- [ ] Konteneryzacja w Dockerze

---

##  Jak uruchomić projekt?
1. Sklonuj repozytorium na swój komputer.
2. Zainstaluj wymagane pakiety:
   ```bash
   pip install pandas requests scikit-learn