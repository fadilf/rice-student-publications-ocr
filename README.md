# Rice Student Publications OCR: Public-Domain Subset

This repository contains only the public-domain portion of the raw page-level OCR JSON for two Rice University student publication collections:

- `data/thresher/`: OCR for public-domain *The Rice Thresher* source PDFs through December 1930.
- `data/campanile/`: OCR for public-domain *The Campanile* volumes through 1930.
- `metadata/`: source PDF manifests copied from the OCR pipeline.
- `source_rights.jsonl`: item-level rights statements scraped from Rice University Digital Collections for the source PDFs.

This is a subset of the full Rice student-publications corpus. The OCR was generated from source PDFs pulled from Rice University Digital Collections:

- *The Rice Thresher*: https://digitalcollections.rice.edu/the-rice-thresher
- *The Campanile*: https://digitalcollections.rice.edu/the-campanile

The full scanned collections, including material not included in this repository, are available from the Rice Digital Collections links above. See `RIGHTS.md` for the item-level public-domain basis for this subset.
See `NOTICE` for this repository's conservative rights and license notice.

Each collection contains one page tree:

```text
data/thresher/pages/<issue_id>/page-NN.json
data/campanile/pages/<volume_id>/page-NN.json
```

The OCR JSON files use the pipeline's page schema:

```json
{
  "regions": [{"cls": "text", "bbox": [0, 0, 0, 0], "text": "..."}],
  "raw_text": "...",
  "render_size": [0, 0],
  "status": "ok",
  "_ocr": {
    "model": "nemotron-parse-v1.2",
    "engine": "nemotron-parse-v1.2"
  }
}
```

Most pages were OCRed with `nemotron-parse-v1.2`. In cases where the primary OCR failed or produced unusable output, the page was OCRed with Gemini or Claude instead. The model used for a page is recorded in that page's `_ocr` object.

Aggregate model counts are in `metadata/ocr_selection_summary.json`.

## Source Links

The original scans are available through Rice University Digital Collections, so this repository does not include the source PDFs.

Issue- and volume-level source links are recorded in `metadata/source_links.jsonl`. Each record includes the Rice Digital Collections item URL, the IIIF manifest URL, and a page-level IIIF canvas URL template. For example, page 2 of an item can be linked by replacing `{page_number}` with `2` in `iiif_canvas_url_template`.

The IIIF manifest for an item lists every page canvas in order and includes image service URLs for the page scans.

## Rights

Every source item included here is marked by Rice University Digital Collections as public domain. Rights information is summarized in `RIGHTS.md` and recorded per PDF in `source_rights.jsonl`. This repository does not provide legal advice; check the linked Rice Digital Collections item records before redistributing source PDFs or making uses that depend on copyright status. To access the full collection, use the Rice Digital Collections links above.

## Disclaimers

OCR is imperfect. The text may contain recognition errors, layout artifacts, missing text, or historical language from the original publications.

The source publications are historical records. Their contents may include outdated, offensive, or harmful language and descriptions.

The full source PDF set is not stored in this git repository.
