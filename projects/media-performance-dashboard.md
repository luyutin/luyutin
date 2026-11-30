# Media Performance Dashboard

A Python and Streamlit dashboard that converts media exports into a consistent reporting format and supports return-on-investment analysis.

## The problem

Exports can differ in their column names, header placement, and sheet layouts. Preparing them for reporting requires recognizing the structure and mapping usable fields to a common schema.

## How it works

1. Upload a workbook and choose a formatter for a supported layout or the general Excel cleaner.
2. Detect the table and map the input fields to a standard reporting format.
3. Use the formatted result in the reporting workflow. A separate dashboard view supports ROI analysis.

## Design decision

The general cleaner uses deterministic rules for workbook parsing. An optional local Ollama model can assist with header detection when layouts are unfamiliar. The rule-based path remains available when the model is unavailable or disabled.

For example, two fictional campaign exports can start their tables on different rows and use different header labels. The cleaner maps both layouts to the same output fields, which makes the results easier to review side by side.

**Stack** · Python, Streamlit, and Excel processing, with optional Ollama assistance.
