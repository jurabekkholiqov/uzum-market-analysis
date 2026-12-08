# Uzum Market: E-Commerce Savdo, FinTech va Logistika Tahlili

**Muallif:** Jurabek Xoliqov  
**Yo'nalish:** Data Analytics · E-Commerce BI · Exploratory Data Analysis (EDA)  
**Texnologiyalar:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook  

---

## 1. Loyiha haqida

Ushbu loyihada O'zbekiston e-commerce bozoridagi **16,917 ta buyurtma** (`orders.csv`, **2025-yil 23-oktabr — 2026-yil 19-oktabr**, umumiy hajmi **12.56 mlrd so'm**) asosida biznes tahlili o'tkazildi.

Tahlil davomida quyidagi asosiy biznes savollariga javob topildi:
1. Kompaniyaning haqiqiy tushumi hamda bekor qilingan / qaytarilgan buyurtmalar sababli yo'qotishlar qancha?
2. FinTech xizmatlari (`Uzum Nasiya`, `Uzum Pay`) savdo hajmi va chek miqdoriga qanday ta'sir ko'rsatmoqda?
3. Hududlar bo'yicha savdo markazlashuvi qay darajada?
4. Pareto (80/20) qonuni savat segmentlarida qanday ishlaydi va mijozlarning to'lov odati chek oshgani sari qanday o'zgaradi?
5. Logistika (`PVZ` vs `Kuryer`) va oylik o'sish dinamikasi qanday?

---

## 2. Asosiy natijalar

| Yo'nalish | Ko'rsatkich | Biznes ma'nosi |
|---|---|---|
| **Buyurtma holati** | **91.8%** yetkazildi (`11.51 mlrd so'm`) | `Cancelled` (5.1%) va `Returned` (3.2%) jami **~1.05 mlrd so'm (8.4%)** yo'qotishga olib kelmoqda |
| **FinTech (`Uzum Nasiya`)** | Buyurtmada **29.2%**, tushumda **45.1%** | Nasiya o'rtacha chekni (~2 barobar) oshiruvchi asosiy moliyaviy drayver |
| **VIP savat × Nasiya** | VIP (`>2M`) xaridlarning **50.6%** i Nasiyada | Qimmat tovarlarda muddatli to'lov hal qiluvchi omil |
| **Pareto 80/20** | VIP toifa soni **8.2%**, tushumi **60.7%** | Kichik guruhdagi VIP mijozlar asosiy daromadni yaratadi |
| **Hududiy disbalans** | Toshkent sh. + viloyat = **48.1%** tushum | Poytaxt va viloyatlar orasida keskin tafovut mavjud |
| **Logistika** | PVZ ulushi **88.1%**, Kuryer **11.9%** | Topshirish punktlari (PVZ) tarmog'i asosiy ustunlikdir |
| **Oylik o'sish** | `2025-11` (`75.3 mln`) → `2026-09` (`2,681.9 mln`) | 10 oyda tushum **35.6 barobar** o'sgan *(2026-10 chala oy — 19 kun)* |

---

## 3. Grafiklar

### Hududlar kesimidagi tushum va disbalans
![Hududiy disbalans](1_hududiy_disbalans.png)

### To'lov turlari va FinTech ulushi
![To'lov turlari](2_tolov_turlari.png)

### Oylar kesimida savdo dinamikasi (`2025-10` — `2026-10`)
![Oylik dinamika](3_oylik_dinamika.png)

### Savat hajmi va To'lov turlari kesishmasi (Heatmap)
![Savat va To'lov Heatmap](4_savat_tolov_heatmap.png)

---

## 4. Biznes tavsiyalar

1. **FinTech integratsiyasi:** `500,000+` so'mlik savatlarda `Uzum Nasiya` taklifini kassa bosqichida birinchi o'rinda ko'rsatish.
2. **Bekor qilishni kamaytirish:** `~1.05 mlrd so'm` lik yo'qotishni qisqartirish uchun qimmatbaho tovarlarda jo'natishdan oldingi SMS/qo'ng'iroq tasdiqlash tizimini kuchaytirish.
3. **Hududiy kengayish:** Savdo past bo'lgan hududlarda (`Qoraqalpog'iston`, `Jizzax`, `Surxondaryo`, `Navoiy`) franchayzing PVZ nuqtalarini ko'paytirish va bepul yetkazish aksiyalarini o'tkazish.
4. **Mavsumiy va haftalik rejalashtirish:** Aksiyalarni Juma kechqurun — Shanba ertalabga, ombor va PVZ kuchaytirishni esa Dushanba–Seshanba kunlariga rejalashtirish.

---

## 5. Fayllar tuzilishi

```text
├── Uzum_Market_Portfolio.ipynb   # To'liq kodlar, grafiklar va biznes xulosalar
├── orders.csv                    # 16,917 ta tranzaksiya ma'lumotlar bazasi
├── 1_hududiy_disbalans.png       # Hududlar kesimida tushum grafigi
├── 2_tolov_turlari.png           # To'lov turlari bo'yicha tushum ulushi
├── 3_oylik_dinamika.png          # Oylik savdo o'sishi grafigi
├── 4_savat_tolov_heatmap.png     # Savat hajmi × To'lov turi Heatmap
└── README.md                     # Loyiha hujjati
```

---

## 6. Qanday ishga tushiriladi?

1. Repozitoriyni yuklab oling:
   ```bash
   git clone https://github.com/jurabekkholiqov/uzum-market-analysis.git
   ```
2. Kerakli kutubxonalarni o'rnating:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. `Uzum_Market_Portfolio.ipynb` faylini **VS Code** yoki **Jupyter Notebook**da ochib, **Run All** tugmasini bosing.

---

**Bog'lanish:** [GitHub (@jurabekkholiqov)](https://github.com/jurabekkholiqov)
