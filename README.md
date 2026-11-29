# Jet Motorları İçin Kalan Ömür (RUL) Tahmini — NASA C-MAPSS FD001

Bir jet motoru ne zaman bakıma girmeli? Çok erken bakım gereksiz maliyet yaratır, çok geç kalmak ise arıza ve güvenlik riski doğurur. Bu projede, NASA'nın **C-MAPSS (FD001)** turbofan motor simülasyon verisi üzerinden, sensör ölçümlerine bakarak bir motorun arızaya kadar kaç uçuş döngüsü (cycle) daha çalışabileceğini — yani **Kalan Faydalı Ömrünü (Remaining Useful Life — RUL)** — tahmin eden bir kestirimci bakım modeli geliştirildi.

Bu projede amaç yalnızca düşük bir RMSE yakalamak değil; gerçek hayatta çok daha tehlikeli olan **geç tahminleri (arızayı kaçırmayı)** daha ağır cezalandıran **NASA S-Score** metriğini de mümkün olduğunca aşağı çekmekti.

---

## Veri Seti ve Proje Yapısı

Çalışmada C-MAPSS veri setinin tek sabit çalışma koşulu ve tek arıza modu (yüksek basınç kompresörü — HPC bozulması) içeren **FD001** alt kümesi kullanıldı:

- **`train_FD001.txt`:** Arızalanana kadar çalıştırılmış **100 motor** (20.631 satır; motor ömürleri 128 ile 362 döngü arasında, ortalama ~206 döngü).
- **`test_FD001.txt`:** Ömürlerinin rastgele bir noktasında kaydı kesilmiş **100 motor**.
- **`RUL_FD001.txt`:** Test motorlarının son gözlenen döngüsündeki gerçek kalan ömür değerleri.

Motorlar ömürlerinin başlarında sağlıklı davrandığı için hedef değişken literatürdeki yaygın yaklaşıma uygun olarak üstten **125 döngü** ile sınırlandı (`RUL_clipped`).

> **Veri Kaynağı:** Saxena, A., & Goebel, K. (2008). *Turbofan Engine Degradation Simulation Data Set*. NASA Ames Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA.  
> **İlgili Yayın:** Saxena, A., Goebel, K., Simon, D., & Eklund, N. (2008). *Damage propagation modeling for aircraft engine run-to-failure simulation*. Proc. IEEE Int. Conf. Prognostics and Health Management (PHM '08), pp. 1–9, doi: 10.1109/PHM.2008.4711414.

```text
predictive-maintenance/
├── data/
│   └── raw/
│       ├── train_FD001.txt
│       ├── test_FD001.txt
│       └── RUL_FD001.txt
├── notebooks/
│   └── _eda.ipynb          # Keşifsel analiz, ilk denemeler (Steps 1–5) ve güncel final akış (Steps 6–9)
└── README.md
```

---

## Nasıl Bir Yol İzledik?

Başlangıçta standart bir yaklaşım denendi: sabit kalan 10 sütun elendi, geriye kalan **14 aktif sensör** üzerinden XGBoost ve LightGBM baseline modelleri kuruldu. Ardından temel hareketli ortalama/standart sapma özellikleri eklendi; fakat test RMSE'si **~17.5** civarında takılı kaldı.

İki şüphemiz vardı: motorlar arasındaki başlangıç sensör seviyesi farkları ham değerleri gürültülü hâle getiriyor olabilir ve tekil 20 motorluk doğrulama seti test dağılımını tam yansıtmıyor olabilirdi. Bunun üzerine güncel final pipeline şu dört temel fikirle yeniden kuruldu:

1. **Motora Özgü Başlangıç Referansı (`Drift`):**
   Her motorun ilk `BASELINE_N` (CV ile seçilen: `20`) döngüsünün ortalaması, o motorun kendi "sağlıklı baz çizgisi" kabul edildi. Sensörlerin o andaki değerinden bu başlangıç referansı çıkarılarak (`s_t - baseline`) her motor kendi başlangıcına göre normalize edildi. Hesap tamamen geçmişe dönük (nedensel) yapıldığı için geleceğe dair bilgi sızdırılmadı.
2. **Zaman Serisi Özellikleri ve Sağlık İndeksi (`HI`):**
   Anlık gürültüyü süzmek ve yıpranma hızını yakalamak için `5/10/20/30/50` döngülük hareketli ortalamalar, standart sapmalar, üstel hareketli ortalamalar (`EWMA`), son `10/20` döngünün doğrusal eğimi (`slope`) ve bu drift serilerinden PCA ile çıkarılan tek bir bileşik **Sağlık İndeksi (`HI`)** üretildi. PCA her çapraz doğrulama katında yalnızca o katın eğitim motorlarıyla fit edildi.
3. **Özellik Sadeleştirme (256 → 60):**
   Çok sayıda benzer pencere yerine, çapraz doğrulamadaki ortalama önem skorlarına göre en güçlü **60 özellik** tutuldu. Hem eğitim hızlandı hem doğrulama hatası düştü.
4. **Testle Hizalı Doğrulama (Test-Aligned CV):**
   Model, özellik ve hiperparametre seçimlerinin tamamı yalnızca `train_FD001.txt` içindeki 100 motorla, 5 katlı `GroupKFold` üzerinden yapıldı. Dışarıda kalan motorlar test setindeki gibi rastgele noktalardan kesildi (motor başına 5 kesim = 500 kesim) ve yalnızca kesim anındaki son döngü değerlendirildi. Test seti (`test_FD001.txt`) seçim sürecine hiç karıştırılmadan yalnızca en sonda ölçüm için kullanıldı.

*(Not: Ağaç tabanlı modeller ölçekten etkilenmediği için ana özelliklerde ölçekleyici kullanılmadı; `StandardScaler` yalnızca PCA girdisinde uygulandı.)*

---

## Sonuçlar

Aşağıdaki tablo, modellerin hiç görmediği **100 test motorunun son döngüsündeki** performans gelişimini gösteriyor:

| Model / Aşama | Özellik | Test RMSE (Raw) | Test RMSE (Clip 125) | Test MAE | Test R² | NASA S-Score |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline XGBoost *(Eski Step 1)* | 14 | 17.89 | 16.93 | 12.71 | 0.815 | 883.5 |
| Baseline LightGBM *(Eski Step 1)* | 14 | 17.86 | 16.87 | 12.67 | 0.815 | 891.0 |
| Legacy Ensemble *(Eski Step 5)* | 77 | 17.52 | 16.37 | 12.68 | 0.822 | 550.5 |
| Güncel Tuned Ensemble (`Seed=42`) | 60 | 11.68 | 10.52 | 8.57 | 0.921 | 197.0 |
| **Güncel 5-Tohum Ortalama ± Std** | **60** | **11.60 ± 0.06** | **10.42 ± 0.07** | — | **0.922 ± 0.001** | **191.5 ± 3.4** |
| **Güncel Multi-Seed Blend (5 Seed)** | **60** | **11.58** | **10.39** | **8.46** | **0.922** | **190.3** |

- **İlk özellik çalışmasına (Legacy Step 5) kıyasla:** Test RMSE yaklaşık **%34** azaldı (`17.52` → `11.60`), NASA S-Score ise yaklaşık **%65** düştü (`550.5` → `191.5`).
- **Ham baseline modele (Step 1) kıyasla:** Test RMSE **%35.3** azaldı (`17.89` → `11.58`), R² `%81.5`'ten `%92.2`'ye yükseldi ve NASA S-Score **%78.5** düştü (`883.5` → `190.3`).
- **Kararlılık ve belirsizlik notu:** 5 farklı tohumda RMSE yalnızca `±0.06` oynuyor, yani model rastgeleliğe duyarlı değil. Test seti 100 motordan ibaret olduğu için asıl belirsizlik bundan büyük; sonucu **"11–12 döngü bandında bir hata"** diye okumak daha doğru.

---

## Neler İşe Yaradı, Neler Yaramadı?

Bu projede en öğretici kısım, kâğıt üzerinde mantıklı görünen bazı fikirlerin veride nasıl davrandığını görmek oldu:

- **Yeni özellik seti ve 20 döngülük referans:** Yeni özellik seti (drift, uzun pencereler, eğim ve HI birlikte) CV RMSE'yi `19.42`'den `12.13`'e düşürdü; referansı 20 döngüye çıkarmak (`BASELINE_N = 20`) `11.46`'ya indirdi. Hangi parçanın ne kadar katkı yaptığını tek tek ölçmedik.
- **256 özellik yerine Top-60 daha iyi çalıştı:** Gereksiz pencereleri atmak hem hızı artırdı hem CV hatasını biraz daha iyileştirdi (`11.46` → `11.34`). Yeni set üzerinde testle hizalı kesim CV ile yeniden tuning yapılınca CV RMSE **`10.76`**'ya kadar indi.
- **`time_cycles`'ı çıkarmak skoru bozdu:** Referans uzunluğu `10` ve eski hiperparametrelerle yapılan CV kıyaslamasında `time_cycles` çıkarıldığında CV RMSE **`12.13`'ten `15.19`'a** yükseldi; bu yüzden özellik setinde tutuldu. *Muhtemel açıklama:* `time_cycles` tek başına yanıltıcı olabilse de, `drift` özellikleriyle birlikte kullanıldığında modelin yıpranma hızını (`sapma / geçen süre`) tahmin etmesine yardımcı oluyor olabilir.
- **Son `k` döngü tahmin düzeltmesi (`k > 1`) işe yaramadı:** RUL her döngüde 1 azaldığı için son `k` tahmini son döngüye taşıyıp ortalamayı denedik. Ancak yeni özellik seti zaten 30–50 döngülük pencereler ve EWMA ile gürültüyü yeterince temizlediği için `k > 1` değerleri CV hatasını artırdı (`10.76` → `12.07`). Sonuç olarak düzeltmesiz `k = 1` korundu.
- **Sert korelasyon elemesi (`|r| >= 0.95`) bilgi kaybı yaptı *(notebook'un ilk sürümünde denendi)*:** İlk sürümde korelasyon filtresiyle 38 özelliğe inildiğinde, yalnızca önem skoruyla seçilen 78 özellikli sete göre daha kötü sonuç alındı (bu kıyaslamada özellik sayısının 78'den 38'e düşmesi de etkiliydi). *Muhtemel açıklama:* Aynı sensörün farklı pencere uzunlukları yüksek korelasyonlu olduğu için elenince ağaçların kısa/uzun vade farklarını kullanma gücü azalmış olabilir. Önem skoru tabanlı seçim daha iyi sonuç verdi ve güncel notebook'ta yalnızca bu dal bırakıldı.

---

## Kısıtlar ve Gerçek Hayat Varsayımları

Modelin güçlü performansı tek bir kritik varsayıma dayanıyor: **motoru ilk gününden (veya bakım sonrası sıfırlanmış sağlıklı döneminden) itibaren izleyebilmek.**

Eğer sahada yarı ömrüne gelmiş, geçmiş kaydı olmayan bir motora yeni sensör takılırsa, eldeki ilk 20 döngü zaten yıpranmış duruma ait olur. Bu durumda `s_t - baseline` neredeyse sıfır çıkar; model motoru olduğundan sağlıklı sanıp **tehlikeli geç tahmin** yapabilir. Gerçek bir üretim sisteminde bu riski yönetmek için iki katmanlı bir yapı gerekir: ilk günden izlenen motorlar için bu drift tabanlı ana model, geçmişi eksik motorlar içinse drift kullanmayan (veya filo ortalamasını baz alan) bir yedek (fallback) model.

Ayrıca mevcut model yalnızca sabit çalışma koşuluna sahip **FD001** içindir; değişken uçuş koşulları içeren FD002/FD004 veri setlerine geçmeden önce çalışma rejimine göre ayrı normalizasyon gerekir.

---

## Kurulum ve Çalıştırma

Python 3.13 ile çalıştırıldı. Gerekli kütüphaneleri kurup notebook'u baştan sona çalıştırabilirsiniz:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost lightgbm jupyter
jupyter notebook notebooks/_eda.ipynb
```

Tüm rastgele tohumlar ve deney parametreleri notebook'un en başındaki konfigürasyon hücresinde toplanmıştır:
- **Ana tohum:** `SEED = 42`
- **Çoklu-tohum doğrulaması:** `MULTI_SEEDS = [42, 7, 123, 2024, 999]`
- **Sabitler:** `RUL_CLIP = 125`, `5-Fold GroupKFold` (motor başına 5 kesim), aday listeleri (`BASELINE_N ∈ {5, 10, 20}`, `Top-K ∈ {60, 80, 100}`, `k ∈ {1, 3, 5, 10, 15, 20}`)
- **Seçilenler:** `BASELINE_N = 20`, `Top-60`, `k = 1` *(adaylardan CV ile)*

---

## İleride Neler Geliştirilebilir?

- **Sekans modelleri:** 1D-CNN, Bi-LSTM veya Transformer tabanlı bir zaman serisi modeli kurup mevcut XGBoost/LightGBM ensemble'ı ile birleştirmek (stacking).
- **Çoklu çalışma koşullarına uyarlama (FD002 / FD004):** `opr_setting` sütunlarını kümeleyerek (ör. K-Means) her uçuş rejimi için ayrı normalizasyon eklemek.
- **Daha geniş ve hedefe odaklı tuning:** XGBoost/LightGBM için doğrudan NASA S-Score'u optimize eden özel bir asimetrik kayıp fonksiyonu yazmak ve Optuna ile daha geniş bir arama uzayı taramak.
- **Modüler üretim kodu:** Notebook'taki özellik mühendisliği ve eğitim akışını `src/` altında temiz Python modüllerine ve eğitilmiş model dosyalarına (`joblib`) ayırmak.
