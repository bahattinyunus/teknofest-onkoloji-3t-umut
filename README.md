<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-onkoloji-3t-umut`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->




![Onkolojide 3T Banner](assets/oncology_3t_premium_banner.png)

# 🔬 UMUT-3T — Multimodal MRI & Biotech AI Platform (v3.1 Kapsamlı Sürüm)
> **TEKNOFEST 2026: Onkolojide 3T Yarışması — Tam Kapsamlı (12/12) Egemenlik Seviyesi Karar Destek Sistemi**

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive-3f4f75?logo=plotly&logoColor=white)](https://plotly.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Premium_Dashboard-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

UMUT-3T, **TEKNOFEST 2026 Onkolojide 3T** yarışmasının tüm teknik kategorilerini (1-12) kapsayan en gelişmiş yapay zeka ekosistemidir. 
**v3.1 Güncellemesi:** Yapay Zeka Klinik Asistan (Chatbot), İlaç-Protein etkileşim ağ grafikleri (Network Graph) ve V3.0'ın interaktif grafik özellikleri ile güçlendirilmiştir.

> **Not:** Bu proje **ARAT Takımı** altında geliştirilmektedir.

---

## 📽️ 1. Sistem Görünümü (Showcase)

### 🧩 1.1. 3B Segmentasyon & XAI
4 modaliteli MRI verisi üzerinden tümör alt bölgelerinin %89+ Dice skoruyla ayrıştırılması ve XAI (Grad-CAM) ile hekim kontrolü.
![3D Segmentation](assets/gliosight_3d_seg.png)

### 🧬 1.2. İlaç Keşfi & Neoantijen Tahmini (Cat 3/4)
Yapay zeka tabanlı moleküler docking simülasyonu ile kişiselleştirilmiş ilaç bağlanma afinitesi ve aşı dizi önerileri.
![Biotech Discovery](assets/gliosight_biotech_discovery.png)

### 📈 1.3. Sağkalım & RANO Yanıt Analizi (Cat 9)
Sayısal radyomik veriler üzerinden sağkalım tahmini ve RANO kriterlerine göre otomatik tedavi yanıtı (CR, PR, SD, PD) takibi.
![Survival Analysis](assets/gliosight_survival_chart.png)

### ⌚ 1.4. Algoloji & Giyilebilir İzleme (Cat 10/12)
Giyilebilir cihazlardan gelen HRV ve uyku verileriyle AI tabanlı ağrı şiddeti tahmini ve Opioid-dengeli analjezik protokolü yönetimi.
![Patient Monitoring](assets/gliosight_patient_monitoring.png)

---

## 🚀 2. Öne Çıkan Özellikler (Core Features)

*   **WHO CNS 5 Uyumluluğu:** IDH mutasyonu, MGMT metilasyonu ve 1p/19q kodelesyonu tahminleriyle modern onkolojik standarda tam uyum.
*   **OAR (Organ At Risk) Koruma:** Radyasyon onkolojisinde kritik organlara (Beyin sapı, Optik kiyazma) olan güvenli mesafelerin otomatik analizi.
*   **Tam Otomatik Cerrahi Navigasyon:** 3B navigasyon destekli margin planlama ve eleştirel alan yakınlık uyarısı.
*   **Dijital Patoloji Emülasyonu:** MRI verisinden Ki-67 proliferasyon indeksi ve selülarite tahmini.
*   **KTR/DTR Hazırlık:** Şartnameye %100 uyumlu ÖDR ve YFR rapor taslaklarının otomatik üretimi.

---

## 📂 3. Proje Yapısı
```text
├── assets/             # Premium görseller ve modül şematikleri
├── src/
│   ├── api/            # API ve Streamlit Dashboard (dashboard.py)
│   ├── inference/      # AI Model çıkarım boru hatları (Radiogenomics, RANO, XAI)
│   ├── models/         # 3D U-Net, Survival ve MGMT mimarileri
│   ├── utils/          # Algoloji, Biyoteknoloji, Radyasyon ve Cerrahi araçları
│   └── main.py         # UMUT-3T Egemenlik Motoru (Sovereignty Engine)
├── experiments/        # Eğitim konfigürasyonları ve analiz metrikleri
├── docs/               # Yarışma rapor taslakları (ÖDR, YFR), Etik ve KVKK dokümanları
└── requirements.txt    # Gerekli kütüphaneler
```

---

## 💻 4. Kurulum ve Kullanım

### 4.1. Kurulum
```bash
git clone https://github.com/bahattinyunus/teknofest-onkoloji-3t-umut.git
cd teknofest-onkoloji-3t-umut
pip install -r requirements.txt
```

### 4.2. İnteraktif Dashboard (Önerilen)
Hekim arayüzünü (v3.0 - Sovereignty Tier) başlatmak için:
```bash
streamlit run src/api/dashboard.py
```

---

## 📅 5. Teknik Uyumluluk (ÖDR/YFR)
UMUT-3T, TEKNOFEST 2026 Onkolojide 3T yarışma şartnamesindeki **12 ana kategorinin tamamını** (yazılım, AI, biyoteknoloji ve biyomedikal cihaz) doğrudan kapsamaktadır. 

*Detaylı teknik uyumluluk matrisi için:* `docs/TEKNOFEST_TECHNICAL_COMPLIANCE.md`

---
*Bu doküman TEKNOFEST 2026 yarışma kriterlerinin en üst seviyesini karşılamak üzere tasarlanmıştır.*




<h3 align="center">TEKNOFEST Projesi</h3>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🔬 UMUT-3T — Multimodal MRI &amp; Biotech AI Platform (v3.1 Kapsamlı Sürüm) — TEKNOFEST</h3>

<p>
  <i>Millî Teknoloji Hamlesi yolunda, yerli ve milli teknolojinin öncü projesi. 🇹🇷</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/teknofest-onkoloji-3t-umut#readme">
    <img src="https://img.shields.io/badge/TEKNOFEST-%C4%B0DA-C8102E?style=for-the-badge" alt="TEKNOFEST: TEKNOFEST" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/teknofest-onkoloji-3t-umut#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
