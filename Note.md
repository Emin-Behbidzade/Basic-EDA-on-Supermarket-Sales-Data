# Basic-EDA-on-Supermarket-Sales-Data

## Bu versiyada nə düzəldildi

1. **"Yanvar ayı ən yüksək satışa malikdir" iddiası əvvəllər kodla dəstəklənmirdi** — Month üzrə aqreqasiya notebook-da yox idi. İndi əlavə edildi və icra edildi: Yanvar həqiqətən 3 ay arasında ən yüksəkdir (116 292 TRY), lakin dataset yalnız 3 ay əhatə edir (2019-01-01 → 2019-03-30) — bu, illik təkrarlanan mövsümi pattern deyil, sadəcə müşahidə olunan 3 ayın müqayisəsidir.
2. **gross margin percentage bonusu genişləndirildi** — sadəcə `.unique()` çap etmək əvəzinə, sütunun niyə hər sətirdə sabit (4.76%) olduğu riyazi olaraq izah edildi: `gross_income / Total × 100` düsturu ilə hesablanıb və bu nisbət 5%-lik sabit vergi dərəcəsindən irəli gəldiyi üçün hər əməliyyatda eynidir. Nəticə: bu sütun filial/məhsul xətti müqayisəsi üçün heç bir fərqləndirici məlumat daşımır və analitik olaraq istifadə edilməməlidir.
3. **note.md indi 4 actionable business insight formatındadır** (əvvəlki versiyada faktların sadə təsviri var idi, konkret tövsiyə yox idi).

## Metodologiya

- Dataset: 1000 sətir, 17 sütun; missing value və dublikat sətir yoxdur
- `Date` datetime formatına çevrildi, `Time`-dan `Hour`, `Date`-dən `Month` sütunları yaradıldı
- Satış Branch, Product line, Customer type, Gender, Hour və Month üzrə qruplaşdırılaraq təhlil edildi
- Satış məbləği üçün `Total`, müştəri məmnuniyyəti üçün `Rating` sütunlarından istifadə olundu
- `gross margin percentage` sütunu riyazi olaraq yoxlanıldı və analizdən çıxarıldı (aşağıya bax)

## Əsas rəqəmlər

- Branch A: 106 200 TRY (340 sifariş), Branch B: 106 198 TRY (332), Branch C: 110 569 TRY (328) — demək olar bərabər paylanma
- Ən yüksək satışlı məhsul xətti: Food and beverages (56 145 TRY), ən aşağı: Health and beauty (49 194 TRY)
- Member: 501 sifariş / 164 223 TRY, Normal: 499 sifariş / 158 743 TRY
- Ən aktiv saat: 19:00 (39 700 TRY), ikinci: 13:00 (34 723 TRY)
- Aylar üzrə: Yanvar 116 292 TRY (352 sifariş), Fevral 97 219 TRY (303), Mart 109 456 TRY (345) — **yalnız 3 aylıq dataset**
- Orta reytinq: Branch C (7.07) > Branch A (7.03) > Branch B (6.82); Food and beverages ən yüksək reytinqli xəttdir (7.11)

## 4 Actionable Business Insight

1. **Branch B həm ən aşağı ümumi satışa (106 198 TRY), həm də ən aşağı orta müştəri reytinqinə (6.82) malikdir — bu iki göstərici birlikdə Branch B-də əməliyyat problemi olduğuna işarə edir.** Branch C daha az sifariş (328) qəbul etsə də, daha yüksək gəlir (110 569 TRY) və reytinq (7.07) göstərir, yəni orta çek və müştəri təcrübəsi daha yaxşıdır. **Tövsiyə:** Branch B-də müştəri xidməti auditi keçirilsin (heyət sayı, gözləmə müddəti, mağaza düzülüşü) və Branch C-nin təcrübəsi (yüksək orta çek + yüksək reytinq) nümunə kimi tətbiq edilsin.

2. **Saat 19:00 ən yüksək satış saatıdır (39 700 TRY) — bu, gündüz saatlarından (10:00-15:00 arası ~31-35K) 15-25% yüksəkdir.** Bu, axşam vaxtı iş yerindən sonra alış-veriş davranışını göstərir. **Tövsiyə:** 18:00-20:00 aralığında əlavə kassir/heyət planlaşdırılsın ki, pik saatda sıra gözləməsi müştəri məmnuniyyətini aşağı salmasın; bu saatlarda hədəflənmiş "axşam təklifləri" kampaniyaları sınaqdan keçirilə bilər.

3. **Health and beauty ən aşağı satışlı məhsul xəttidir (49 194 TRY), lakin Food and beverages-dən yalnız 12.5% geridədir — böyük fərq yoxdur, buna görə "zəif xətt" kimi silinməməlidir.** Bütün 6 məhsul xətti nisbətən balanslaşdırılmış performans göstərir (49K-56K aralığında). **Tövsiyə:** Health and beauty-ni kəskin şəkildə azaltmaq əvəzinə, çarpaz-satış (məs. Food and beverages ilə birgə promosiya) sınaqdan keçirilsin ki, aradakı kiçik fərq bağlana bilsin.

4. **Yanvar ayının 3 ay arasında ən yüksək satışa malik olması faktdır (116 292 TRY), lakin bu, yalnız 3 aylıq dataset üzərində müşahidədir — illik mövsümi trend kimi ümumiləşdirilməməlidir.** Fevral 16.4% aşağı satış göstərib. **Tövsiyə:** Mövsümi planlaşdırma qərarları (stok, kadr, marketinq büdcəsi) üçün ən azı 12 aylıq tam data toplanmalıdır; hazırkı 3-aylıq datadan "Yanvar ən yaxşı aydır" kimi illik nəticə çıxarmaq statistik cəhətdən əsassızdır.
