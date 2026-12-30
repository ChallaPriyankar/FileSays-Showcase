# FileSays

**Ask a question across local PDFs and check the answer on the original page.**

[Product walkthrough](https://challapriyankar.github.io/filesays.html) · [Plans](https://challapriyankar.github.io/filesays.html#pricing) · [Portfolio](https://challapriyankar.github.io/)

## From question to source

A technician wants the display code for an Oriole unit. FileSays answers **OR-417** and shows the passage on page 1 of the equipment manual. The technician can open that page to verify the code and revision.

![FileSays answering a question with a citation to the fictional Oriole manual](assets/answer.png)

Ask the same manual about a staff parking allowance and the answer changes to **“Insufficient evidence in the selected documents.”** The example uses fictional data. No customer files appear here.

<details>
<summary>See the unsupported question</summary>

![FileSays declines to invent a parking allowance](assets/insufficient.png)

</details>

<details>
<summary>See the document library</summary>

![Empty library with PDF upload and question controls](assets/dashboard.png)

</details>

## How it works

| Stage | Engineering choice |
| --- | --- |
| Import | Extract text and tables from searchable PDFs. Retain the filename and page for each passage. |
| Retrieve | Combine FAISS vector search for related concepts with BM25 for exact terms such as model numbers. Use structured SQLite queries for supported table lookups. |
| Rank | Score candidate passages against the question with a cross-encoder when the selection exceeds the evidence budget. |
| Answer | Run Qwen locally through Ollama. Return cited excerpts so the reader can inspect the evidence. |

The application uses Python and FastAPI. Docker supports self-hosted deployment with local storage. Users can search across the library or restrict a question to selected files.

## Evaluation

On **101 manually graded questions across 18 public PDFs**, the evaluated pipeline produced **84 correct outcomes (83.2%)**, counting appropriate refusals. The previous pipeline scored 87/101. Additional verification rejected some supported answers and increased latency. These results apply to that test set only.

Scanned PDFs need OCR before import. Merged table headers and similar row labels can cause retrieval errors. Verify important answers against the original page.

## Access

This repository contains the product overview and screenshots. The application source is private. For a demonstration or commercial licensing, [contact the developer through the product page](https://challapriyankar.github.io/filesays.html).

Copyright © 2026 Challa Priyankar. All rights reserved for the original showcase materials.
