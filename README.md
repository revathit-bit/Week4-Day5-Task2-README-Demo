# AI Resume Analyzer

## 1. Purpose

The AI Resume Analyzer is a tool designed to analyze resumes and compare candidate skills against a given job description.

It extracts structured information from resumes, evaluates how well a candidate matches a job description, calculates a matching score, and provides reasons for the result.

### Key Features
- Resume upload and text extraction.
- Structured resume information in JSON format.
- Skill matching against job requirements.
- Candidate matching score.
- Explanation of matched and missing skills.
- Input validation and error handling.

## 2. Architecture

The application follows this workflow:

1. User uploads a resume.
2. The application extracts resume text.
3. The extracted information is converted into structured data.
4. The system compares candidate skills with job requirements.
5. A matching score is calculated.
6. The application returns the score, matched skills, missing skills, and explanation.

### Architecture Flow

User → Resume Upload → Text Extraction → Structured Data → Skill Matching → Score and Explanation → Output

## 3. Setup Instructions

### Prerequisites
- Python 3.12 or later
- VS Code
- Git
- Required Python packages

### Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

### Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

## 4. Environment Variables

Create a `.env` file in the project directory.

Copy the variables from `.env.example`.

Add your required API key or configuration values.

Never upload your actual `.env` file or API keys to GitHub.

## 5. Run the Application

Start the FastAPI application using:

```bash
uvicorn main:app --reload
```

Open the API documentation:

```text
http://127.0.0.1:8000/docs
```

Upload a resume using the available API endpoint.

## 6. Example cURL Request

```bash
curl -X POST "http://127.0.0.1:8000/analyze" ^
  -F "file=@resume.pdf"
```

Note: Replace `/analyze` with the actual endpoint implemented in the project if it differs.

## 7. Limitations

- Resume extraction may fail for scanned or poorly formatted documents.
- AI-generated results may contain incorrect or incomplete information.
- Matching scores depend on the quality of the job description and resume.
- The system may not understand every skill or equivalent job title.
- A high matching score does not guarantee job performance.
- Human review is necessary before making recruitment decisions.

## 8. Fairness and Bias Note

The system should evaluate candidates based on job-related skills and qualifications.

It should not make decisions based on gender, age, religion, caste, ethnicity, disability, or other protected characteristics.

The matching score should be treated as decision-support information, not as an automatic hiring decision.

Human reviewers should regularly check results for unfair patterns and biased outcomes.

## 9. Testing

The project includes automated tests to check:
- Valid resume inputs.
- Invalid inputs.
- Resume matching results.
- Error handling.
- Expected output structure.

Run tests using:

```bash
pytest -v
```

## 10. Conclusion

The AI Resume Analyzer demonstrates resume processing, structured information extraction, skill matching, scoring, and explainable results.

It is intended to assist human reviewers rather than replace human recruitment decisions.

## 11. Future Improvements

- Improve resume parsing accuracy.
- Support additional resume formats.
- Add more fairness evaluation tests.
- Improve matching explanations.