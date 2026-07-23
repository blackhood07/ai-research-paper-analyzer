# AI-Powered Research Paper Analyzer

A multi-agent AI system built using **n8n Cloud** that automatically
analyzes academic research papers, generates structured summaries,
extracts citations, identifies key insights, and performs automated
quality review with iterative improvement.

This project was developed as part of the **AI Agent Developer Intern
Technical Assignment** for **Vilambo Private Limited**.

## Features

-   Accepts research papers as Uploaded PDF, PDF URL, or plain text.
-   Multi-Agent Architecture:
    -   Boss Agent (Workflow Orchestrator)
    -   Paper Analyzer Agent
    -   Executive Summary Agent
    -   Citation Extractor Agent
    -   Key Insights Agent
    -   Review Agent
-   Automatic PDF text extraction.
-   Quality review with scoring, feedback, retries, and retry limits.
-   Generates a structured Research Brief.

## Architecture

``` text
User Input (PDF / URL / Text)
        |
Detect Input Mode
        |
Extract / Normalize
        |
Boss Agent (Workflow)
        |
Paper Analyzer -> Review
        |
Approved?
  | Yes
  v
Summary   Citations   Insights
   \         |         /
      Review Each
           |
Combine Research Brief
           |
      Final Output
```

## Agents

### Boss Agent

Coordinates the workflow, invokes specialized agents, manages review,
and combines approved outputs.

### Paper Analyzer

Extracts metadata, methodology, experiments, findings, and limitations.

### Executive Summary

Produces a concise summary of the paper.

### Citation Extractor

Extracts references, authors, titles, and publication years.

### Key Insights

Generates practical takeaways and applications.

### Review Agent

Scores every AI response for accuracy, completeness, clarity, and
grounding. Responses below the threshold are regenerated with feedback.

## Workflow

1.  Receive PDF, URL, or paper text.
2.  Detect input type.
3.  Extract and normalize paper text.
4.  Paper Analyzer processes the paper.
5.  Review Agent validates the output.
6.  Summary, Citation, and Insights agents execute.
7.  Each output is reviewed.
8.  Boss Agent combines approved outputs into the final Research Brief.

## Technologies

-   n8n Cloud
-   OpenAI GPT-4o Mini
-   AI Agent Nodes
-   Structured Output Parser

## Project Structure

``` text
AI-Research-Paper-Analyzer/
├── workflows/
├── prompts/
├── screenshots/
├── sample/
├── README.md
└── architecture.png
```

## Future Improvements

-   Streamlit/React UI
-   RAG with Vector Database
-   Multi-paper comparison
-   Export to PDF/DOCX

## Author

**Musharaf Maqbool**

AI Agent Developer Assignment -- Vilambo Private Limited
