# AI Monitoring and Reporting

A Python and Streamlit application that turns structured LLM usage records into configurable monitoring indicators and an editable Word report.

## The problem

Reviewers need a consistent way to collect usage records, apply defined monitoring indicators, and prepare a report for human review. The input fields and evaluation options can vary with the monitoring configuration.

## Workflow

1. Prepare a monitoring configuration and download the matching input template.
2. Import structured LLM usage records and run the configured indicators.
3. Review the results and export an editable Word report.

## Design decision

The configuration and input template are linked. A reviewer can see which fields the selected indicators expect before collecting records. Exporting a Word document gives reviewers a practical format for adding context and completing the report.

**Stack** · Python, Streamlit, spreadsheet input, and Word document generation.

See the [source repository](https://github.com/luyutin/AI_government) for setup and usage documentation.
