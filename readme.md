# CareerFit AI

A recruiter-style AI assistant that matches CVs to job descriptions, ranks role fit, identifies skill gaps, and suggests profile improvements.

## Overview

CareerFit AI is a lightweight portfolio project designed to simulate a practical recruitment and talent-matching workflow. It compares a candidate profile against multiple job descriptions, computes semantic and skill-based matching scores, ranks the jobs, highlights missing skills, and generates a stronger profile summary.

The project is built to demonstrate business-focused AI, semantic matching, skill gap analysis, structured outputs, visualization, and simple evaluation in a Google Colab-friendly format.

## Business Problem

Candidates often struggle to understand how well their profile fits a job and what skills they are missing. Recruiters and hiring teams also need fast ways to compare candidate fit across roles. This project addresses that problem by combining semantic similarity and keyword-based skill analysis in a simple AI pipeline.

## Solution

CareerFit AI takes a CV or professional summary and compares it with one or more job descriptions. It uses sentence embeddings to measure semantic relevance and a skill dictionary to identify overlaps and gaps. The final result is a ranked list of jobs with match scores, missing skills, and an improved profile summary.

## Core Features

* CV-to-job semantic matching
* Job ranking by fit score
* Skill overlap analysis
* Missing skill detection
* Suggested profile summary improvement
* Match score visualization
* Simple evaluation across multiple test cases

## Architecture

```mermaid
flowchart TD
    A[CV / Profile Text] --> C[Text Preprocessing]
    B[Job Descriptions] --> C
    C --> D[Skill and Keyword Extraction]
    C --> E[Sentence Embedding Model]
    E --> F[Semantic Similarity Scoring]
    D --> G[Skill Gap Analysis]
    F --> H[Ranking Engine]
    G --> H
    H --> I[Match Report]
    I --> J[Visualization]
    I --> K[Evaluation Metrics]
```

## Architecture Explanation

* **Text Preprocessing:** Cleans and standardizes the CV and job description text.
* **Skill and Keyword Extraction:** Detects relevant technical and business skills from a predefined skill list.
* **Sentence Embedding Model:** Converts the CV and job descriptions into vector representations.
* **Semantic Similarity Scoring:** Measures how closely the CV matches each job description.
* **Skill Gap Analysis:** Identifies shared skills and missing skills for each role.
* **Ranking Engine:** Combines semantic similarity and skill match ratio into a final score.
* **Match Report:** Produces ranked jobs, missing skills, and a suggested profile summary.
* **Visualization:** Displays the final scores in a chart.
* **Evaluation Metrics:** Summarizes performance using top score, average score, and number of jobs compared.

## Tech Stack

* Python
* Google Colab
* Sentence Transformers
* Scikit-learn
* Pandas
* Matplotlib

## Input

* A CV, resume summary, or profile text
* A list of job descriptions

## Output

For each job, the system returns:

* job title
* company
* semantic score
* skill match ratio
* final score
* matched skills
* missing skills
* suggested profile summary

## Matching Logic

The final score is based on a weighted combination of:

* **semantic similarity score**
* **skill match ratio**

This gives a more balanced result than relying on keywords alone.

## Evaluation

The project includes a simple evaluation layer with:

* number of jobs compared
* top match score
* average match score
* top ranked job

A separate testing block can be used to compare multiple profile types, such as:

* AI / LLM-focused profile
* Data analyst-focused profile
* Balanced AI + analytics profile

This helps verify that the ranking behavior changes appropriately depending on the CV content.

## Example Use Cases

* CV-job fit analysis
* recruiter-style screening demos
* skill gap analysis
* profile optimization support
* career recommendation prototypes

## Project Structure

careerfit-ai/

* careerfit_ai.ipynb
* README.md
* requirements.txt
* careerfit_results.json
* careerfit_test_results.csv
* images/

## How to Run

1. Open the notebook in Google Colab.
2. Run the main project cell.
3. Replace the example `cv_text` and `jobs` with your own input, or use the test demo.
4. Run the testing block to compare multiple profile scenarios.
5. Review the ranked matches, missing skills, and visualizations.

## Why This Project Matters

This project demonstrates how AI can support recruitment and career analysis through semantic similarity, skill-based reasoning, simple evaluation, and clear reporting. It is practical, easy to explain, and aligned with business-facing AI use cases.

## Future Improvements

* PDF resume upload and parsing
* real job posting ingestion
* larger and more adaptive skill taxonomy
* LLM-generated interview suggestions
* stronger evaluation benchmarks
* dashboard interface with Gradio or Streamlit

## Author

Portfolio project built to showcase semantic matching, business analytics, visualization, and recruiter-focused AI workflows.
