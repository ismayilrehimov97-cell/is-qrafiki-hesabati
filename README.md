# İş Qrafiki Hesabatı / Schedule Report Generator (MS Project XML → A3 PDF)

[Azərbaycan dili](#azərbaycan-dili) · [English](#english)

🔗 **Canlı istifadə / Live Demo:** https://ismayilrehimov97-cell.github.io/is-qrafiki-hesabati/

## Azərbaycan dili

MS Project qrafiklərindən (`.xml`) bir kliklə rəhbərlik üçün A3 formatında PDF hesabatı yaradan **100% oflayn** veb alət.

### Nə edir?
- **İcra xülasəsi (KPI):** Bitmə proqnozu, plan/fakt icra faizi, tamamlanan işlərin sayı.
- **Avtomatik S-əyrisi:** İlkin plan (*baseline*), faktiki icra və proqnoz əyriləri.
- **Əsas mərhələlər və 2 həftəlik plan (*Lookahead*):** Yaxın dövrün işləri və fərq günləri.
- **Ümumi və detallı Qant qrafikləri:** Kritik yol (*Critical Path*) və ehtiyat günləri (*Total Float*).
- **Birbaşa redaktə:** PDF-dən əvvəl "Vəziyyət" və "Diqqət tələb edən məsələlər" bölmələrini səhifədə düzəltmək imkanı.

### Necə istifadə etməli?
1. MS Project-də **File → Save As → XML Format (`*.xml`)** seçib faylı saxlayın.
2. Yuxarıdakı canlı linki açın və XML faylını səhifənin üstünə atın.
3. **PDF kimi saxla** düyməsini basıb **Save as PDF** seçin.

> **Məxfilik:** Fayl heç bir serverə göndərilmir — bütün hesablamalar birbaşa sizin brauzerinizdə aparılır.

## English

A **100% client-side (offline)** single-file web tool that converts Microsoft Project schedule exports (`.xml`) into a print-ready A3 landscape executive PDF report. *(Report UI is currently in Azerbaijani.)*

### Key Features
- **Executive KPI Summary:** Forecast finish date, planned vs. actual progress (%), and completed task count.
- **Automated S-Curve:** Baseline plan, actual progress, and forecast trajectory.
- **Key Milestones & 2-Week Lookahead:** Baseline vs. forecast dates and variance in days.
- **Summary & Detailed Gantt Charts:** Highlights critical path tasks, baseline bars, and total float.
- **Inline Narrative Editing:** Edit "Status" and "Key Issues" directly on the page before exporting to PDF.

### How to Use
1. In MS Project, export your schedule via **File → Save As → XML Format (`*.xml`)**.
2. Open the live link above and drag-and-drop the `.xml` file onto the page.
3. Click **PDF kimi saxla** and choose **Save as PDF**.

> **Privacy:** No data ever leaves your computer — all parsing and rendering run locally in your browser.
