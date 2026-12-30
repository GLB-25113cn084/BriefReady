# BriefReady

BriefReady turns a vague project request into a clear brief, showing what is confirmed, unclear and missing.

**Live app:** (https://brief-ready-two-orcin.vercel.app/)

## Features
- Paste a client request and choose a project type
- AI extraction of requirements, shown with the client's own words
- Items with unmatched quotes are moved to Unclear
- Detection of missing essentials
- Client questions with one-click copy
- Sample requests, including Hinglish

## Tech stack
React (CDN), Python, FastAPI, Pydantic, Google Gemini API

## Run locally
1. `cd briefready`
2. `pip install -r requirements.txt`
3. Create a `.env` file containing `GEMINI_API_KEY=your_key`
4. `uvicorn main:app --reload`
5. Open http://127.0.0.1:8000

## Limitations
- Briefs are not saved
- Client replies cannot update a brief yet
- No PDF export
- The AI can misread a request, so review the results

## Team
Arnav Singh, Tanvi Kumari, Vanshika Agarwal, Ayush Gupta  
GL Bajaj Institute of Technology and Management
