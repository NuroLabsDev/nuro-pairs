# Nuro Pairs

Nuro Pairs is an offline tool for reviewing Turkish and English game screenshots side by side. It groups screenshots by name, flags missing or ambiguous pairs, and exports a CSV report.

## Quick start

1. Download [NuroPairs.html](NuroPairs.html) and open it in a desktop browser.
2. Choose **Görüntü seç** to select both languages' images at once, or **Klasör seç** to select a parent folder containing both language folders.
3. Use the filter to review missing screenshots (**Eksik**), matched pairs (**Eşleşti**), duplicates (**Çakışma**), or images with no recognized language code (**Belirsiz**).
4. Choose **CSV indir** to export all results. The filter affects the preview only.

Use PNG, JPEG, or WebP. For example, select `menu_tr.png` and `menu_en.png` together. For folder import, `screens/TR/menu.png` and `screens/EN/menu.png` also form a pair when you select `screens`.

The first `tr` or `en` token identifies the language. Separate that token with a dot, hyphen, underscore, or folder boundary. The remaining path and name segments identify the screen. Keep those segments the same across languages. Each selection replaces the current set.

This prototype supports Turkish and English screenshot pairs and has a Turkish interface. It compares filenames and paths. Review the images visually for layout or translation issues. Files stay in your browser and are not uploaded.

## Türkçe

Nuro Pairs, oyun ekran görüntülerini dosya adlarına göre eşleştirip Türkçe ve İngilizce sürümleri yan yana gösterir.

1. [NuroPairs.html](NuroPairs.html) dosyasını indirip masaüstü tarayıcında aç.
2. **Görüntü seç** ile `menu_tr.png` ve `menu_en.png` gibi dosyaları tek seferde seç. **Klasör seç** ile TR ve EN alt klasörlerini içeren ortak klasörü de açabilirsin.
3. **Eksik** filtresiyle karşılığı bulunmayan ekranları gör. **CSV indir** ile tüm sonuçları dışa aktar.

Her seçim önceki listeyi yeniler. Görseller tarayıcında kalır.
