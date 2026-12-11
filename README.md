# MADD Timebank Audit (Sincron HR)

**Client-specific tool, for MADD only.** The 12 MADD split groups (COR Function) from Sincron HR Pro are built in. Do not reuse it for another client without changing the entitlements.

A single web page that turns screenshots of a MADD employee's leave requests in Sincron HR Pro into a Sincron-branded timebank audit report. The report shows leave used by type, combined totals, and hours **and days** remaining in the Vacation, Personal and Comp banks, with flags for overdrawn, low and fully used banks. It can be downloaded as a PDF or printed.

Live page (GitHub Pages): `https://sincronhr-northamerica.github.io/madd-timebank-audit/`

## How it works

1. Enter the employee's name, the audit year, an optional start date and the split group (COR Function).
2. Upload screenshots of the employee's **Requests** list. Overlapping screenshots are fine.
3. The page reads the screenshots in the browser (Tesseract.js OCR). It shows every request in an **editable review table**, along with warnings for possible duplicates, missing rows, pending requests and comments that mention another year.
4. Generate the report, then **Download PDF** or **Print**.

### Rules applied (same as the manual audits)

- Only **Approved** requests are counted. Canceled, refused and pending requests are listed as excluded.
- Half-day types (½ AM / ½ PM) are 4 h and roll into their main bank. Days = hours ÷ 8.
- Entitlement = main bank + ½ AM bank + ½ PM bank. Personal is 40 + 8 + 8 = 56 h in every group. Comp has no annual credit (it is earned through overtime).
- Requests dated in the following year are excluded. The exception is the first week of the following year, which counts when the carry-over box is ticked (only when confirmed). An optional box sends the first week of the audit year to the previous year.
- Requests dated after today are counted and reported as upcoming.

| Split group | Vacation (main + ½ AM + ½ PM) |
|---|---|
| Mgmt & Non-Mgmt <5 / 5-9 / 10-19 / 20+ years | 120 / 160 / 200 / 240 h |
| COO & Directors <5 / 5-9 / 10-19 / 20+ years | 160 / 200 / 240 / 280 h |
| CEO <5 / 5-9 / 10-19 / 20+ years | 200 / 240 / 280 / 320 h |

## Privacy

Everything runs in the visitor's browser. There is no server, no database, no analytics and no email. Screenshots and employee details are never uploaded or stored. Request comments (Obs) are only checked for mentions of another year or a vacation bank, and are never shown in the report.

## Disclaimer

For audit support only. OCR can misread values, so always check the review table. Verify results against Sincron HR Pro before making payroll, entitlement or disciplinary decisions.

## Embedding in the Sincron HR website (WordPress / Divi 5)

Add a **Code** module to the page and paste:

```html
<iframe id="madd-timebank-audit" title="MADD Timebank Audit"
  src="https://sincronhr-northamerica.github.io/madd-timebank-audit/"
  style="width:100%;border:0;min-height:1400px" loading="lazy"></iframe>
<script>
  window.addEventListener("message", function (e) {
    if (e.origin === "https://sincronhr-northamerica.github.io" && e.data && e.data.maddAuditHeight) {
      document.getElementById("madd-timebank-audit").style.height = e.data.maddAuditHeight + "px";
    }
  });
</script>
```

The frame resizes to fit the page automatically. Suggested page title and slug: **MADD Timebank Audit**, `/madd-timebank-audit/`. Consider setting the page to *noindex* or password-protecting it in WordPress, so it is only used by MADD.

## Publishing (GitHub Pages)

Settings → Pages → *Deploy from a branch* → `main` / `/docs`. It is free for public repositories.

## Files

- `docs/index.html`: the whole app (HTML, CSS, JavaScript)
- `docs/vendor/`: third-party libraries, copied in so the page has no outside dependencies
  - Tesseract.js 5.1.1 and tesseract.js-core 5.1.1 (Apache-2.0)
  - English OCR data `eng.traineddata` 4.0.0_best_int (Apache-2.0)
  - html2pdf.js 0.10.2 (MIT), which includes jsPDF and html2canvas

## Cost

$0. GitHub Pages hosting is free for public repositories, all libraries are open source, and there are no API keys or paid services. The repository contains no secrets and no employee data.
