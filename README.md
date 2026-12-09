<div align="center">

  <!-- Typing Header (Menggunakan Palet Tema Fiscera: #3F5F76 & #5F90B3) -->
  <a href="https://github.com/lutviabdullah/Nutris/blob/main/Fiscera.ipynb">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1000&color=3F5F76&center=true&vCenter=true&width=720&lines=Fiscera+%E2%80%A2+UX%2FUI+Usability+Analytics;Exploratory+Data+Analysis+(n+%3D+17+%7C+15+Features);Python+%E2%80%A2+Pandas+%E2%80%A2+Matplotlib+%E2%80%A2+Seaborn" alt="Fiscera UX Analytics" />
  </a>

  <p>
    Analisis eksploratori dan evaluasi kepuasan pengguna (<em>UX/UI Usability Survey</em>) untuk prototipe aplikasi belanja ikan segar online <b>Fiscera</b>.
  </p>

  <!-- Interactive Launch & Stack Badges -->
  <p>
    <a href="https://colab.research.google.com/github/lutviabdullah/Nutris/blob/main/Fiscera.ipynb" target="_blank">
      <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" />
    </a>
    <img src="https://img.shields.io/badge/Python-3.x-3F5F76?style=flat-square&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
    <img src="https://img.shields.io/badge/Seaborn_%26_Matplotlib-5F90B3?style=flat-square" alt="Visualization" />
    <img src="https://img.shields.io/badge/Dataset-17_Rows_%C3%97_15_Cols-75B1DC?style=flat-square" alt="Dataset" />
  </p>

  <!-- Quick Jump Links -->
  <p>
    <a href="#-pipeline-analisis">Pipeline</a> •
    <a href="#-ringkasan-temuan-uxui">Temuan Utama</a> •
    <a href="#-skor-lengkap-11-indikator">Scorecard</a> •
    <a href="#-cara-menjalankan">Quick Start</a>
  </p>

</div>

---

## 🔄 Pipeline Analisis

```mermaid
flowchart LR
    A[("📄 Fiscera.csv<br/>17 Responden • 15 Kolom")] --> B["🧹 Data Cleaning<br/>0 Missing • 0 Duplikat"]
    B --> C["📊 Deskriptif & Distribusi<br/>Mean • Median • Modus • %"]
    C --> D["📈 Visualisasi<br/>Bar & Pie Chart (Matplotlib/Seaborn)"]
    D --> E["💡 Rekomendasi UX/UI<br/>Validasi Fitur & Audit Warna"]
