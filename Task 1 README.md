# Prompt Engineering Lab

## Project Overview

This project explores prompt engineering techniques for improving the quality and consistency of generative AI responses.

Prompts are developed and tested for three tasks: summarisation, structured information extraction and email writing. Multiple prompt versions are evaluated using five fixed inputs and a six-point scoring rubric.

## Objectives

- Develop prompts for three language-based tasks.
- Test prompts using five fixed inputs.
- Improve prompts through controlled iterations.
- Change one major prompt element at a time.
- Evaluate outputs using a six-point scoring rubric.
- Perform blind scoring where practical.
- Select the best-performing prompt for each task.
- Test selected prompts using a second model.
- Document experiment settings and results.
- Protect API credentials.

## Tools and Technologies

- Python, where required.
- Gemini.
- Groq.
- Ollama.
- LM Studio.
- Language-model APIs or local model interfaces.

## Prompt Categories

### 1. Summarisation

Generate concise summaries while retaining important information and avoiding unsupported details.

### 2. Structured Information Extraction

Extract specified information from text and return it in a consistent structured format.

### 3. Email Writing

Generate professional emails based on a supplied purpose, recipient and tone.

## Project Workflow

1. Prepare five fixed test inputs.
2. Develop an initial prompt for each task.
3. Generate and record baseline outputs.
4. Create refined prompt versions.
5. Change one major prompt element at a time.
6. Record the model and generation settings.
7. Evaluate outputs using the scoring rubric.
8. Perform blind scoring where practical.
9. Calculate average scores.
10. Select the best-performing prompt for each task.
11. Test the selected prompts using a second model.
12. Document observations and limitations.

## Evaluation Rubric

The six evaluation criteria are:

1. Accuracy.
2. Relevance.
3. Completeness.
4. Clarity.
5. Instruction following.
6. Consistency.

## Security

API credentials should be stored securely using environment variables or appropriate local configuration. Sensitive keys should not be committed to shared repositories.

## Expected Outcome

A collection of tested prompts, prompt-version comparisons, evaluation scores, experiment logs and cross-model observations.

## Author
M. Ayshwarya
