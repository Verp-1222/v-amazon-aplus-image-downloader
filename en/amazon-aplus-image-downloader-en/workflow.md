

# Amazon A+ Image Downloader

Use this skill when the user supplies an ASIN list, an Excel ASIN list, or Amazon product URLs and wants competitor A+ creative assets collected and analyzed.

## V2 inputs and outputs

- Accept `.xlsx`, `.xls`, `.csv`, or pasted ASINs / Amazon URLs. Read the first non-empty column that contains valid ASINs; retain the source-row order, deduplicate ASINs, and list malformed or duplicate entries in the final workbook instead of silently discarding them.
- Output one delivery folder containing `竞品A+图库` and `竞品主图图库`, each organized by ASIN, plus the final image ZIP and `web_preview.html`. Also create `竞品A+分析表.xlsx`, `竞品主图分析表.xlsx`, and a Markdown/PDF-ready `设计拆解报告.md`.
- The A+ Excel workbook must contain: `Summary` (counts and download status), `ASIN Input` (original order and validation result), `A+ Asset Index` (one row per image), `Module Analysis` (one row per A+ module), and `Design Takeaways` (one row per ASIN). Do not embed every image in the workbook; link to its relative local path to keep it usable.
- Follow the `Spreadsheets` skill when authoring the workbook, including visual validation. Read [references/design_teardown_schema.md](references/design_teardown_schema.md) before creating the workbook or report.

## Image collection rules

- Normalize each input to a US Amazon product URL unless the user specifies another marketplace.
- Collect Premium/standard A+ modules, comparison-module images, Brand Story assets, and the product-page gallery images. Tag gallery images as `asset_type: product_main_image`, section `商品主图`, and retain their gallery order. Exclude review photos, ads, and recommendation thumbnails unless the user explicitly asks for them.
- Preserve page order and label every asset with its source area and module type. Deduplicate by final resolved image URL or identical downloaded bytes.
- Prefer the largest original Amazon media variant that is available. If it cannot be retrieved, retain the page-rendered image and record that fallback in the manifest.
- Deliver one folder per ASIN, plus one combined `all_asins_manifest.csv`, `README.md`, and ZIP archive. The manifest must include ASIN, product title, source URL, section, module, page order, original URL, downloaded filename, dimensions, and download result.
- Tell the user the count downloaded, count skipped/failed, and the reason for each failure. Never claim that every image was captured if Amazon blocked or omitted content.

## Collection and analysis workflow

1. Read and validate the source list, retain the source order, and process every unique valid ASIN.
2. Load each selected product page and inspect its A+ area. Use browser interaction when needed to expand carousels or obtain dynamically loaded module assets. Do not rely on search-result images.
3. Build a JSON manifest for `scripts/build_aplus_package.py`. Include A+ records and product-page gallery records in visual order. Product main-image records must use `asset_type: product_main_image` and `section: 商品主图`. Do not invent alt text, titles, or module names that are not observable; use a neutral structural label when necessary.
4. Run the packager. It downloads all discovered image URLs concurrently, writes individual and combined CSV manifests, creates a concise README, `web_preview.html`, and a ZIP.
5. Open `web_preview.html` from the completed folder to spot check asset grouping and image availability. It must provide these five action buttons: `下载全部并打包 ZIP`, `只下载 Premium A+`, `只下载 Brand Story`, `只下载商品主图`, and `打开商品页面`. The module filter must include `商品主图`; it must support ASIN/section/status filters and work from the downloaded folder without relying on live Amazon page availability.
6. Analyze A+ modules and product main images separately. For product main images, assess first-frame hierarchy, product scale, scene/background, text treatment, claim clarity, color system, and thumbnail differentiation. Keep observations factual and separate them from recommendations.
7. Create `竞品A+分析表.xlsx`, `竞品主图分析表.xlsx`, and `设计拆解报告.md` using the required schema. Include every failure/omission.
8. Inspect the generated manifests, preview page, a small sample of images, and the workbook. If downloads fail because of temporary Amazon/CDN throttling, make one conservative retry only. Report persistent failures rather than repeatedly retrying.
9. Save the final folder and ZIP as user-facing artifacts and provide their links.

## Manifest format

The packager accepts either a list of product objects or an object containing `products`:

```json
{
  "products": [
    {
      "asin": "B0EXAMPLE",
      "title": "Observed product title",
      "product_url": "https://www.amazon.com/dp/B0EXAMPLE",
      "assets": [
        {
          "asset_type": "aplus_image",
          "section": "Premium A+",
          "module": "hero banner",
          "order": 1,
          "image_url": "https://m.media-amazon.com/images/..."
        }
      ]
    }
  ]
}
```

Product main-image example:

```json
{"asset_type":"product_main_image","section":"商品主图","module":"product gallery","order":1,"image_url":"https://m.media-amazon.com/images/..."}
```

Run:

```bash
python scripts/build_aplus_package.py manifest.json --output 竞品A+图库
```

The script uses only the manifest URLs. Image discovery remains an interactive page-inspection step because Amazon's module markup and lazy loading change frequently.
