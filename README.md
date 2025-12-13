🚀 AI Career Path Recommender (ML + NLP + Streamlit)

A smart AI-powered career guidance system that matches your skills or résumé text to the best career paths using TF-IDF + Cosine Similarity.
The app also identifies skill gaps, recommends learning resources, and generates a personalized 4-week action plan with mini-project ideas — all inside a premium dark-mode UI.

🌟 ✨ Live Demo

🔗 https://ai-career-path-recommender-o93nikvymedh6bfpmwewqz.streamlit.app/

📖 About the Project

Choosing the right career can feel confusing — especially for students who don’t know where they stand or what skills they lack.
This project solves that problem using Machine Learning + NLP + a clean UI, giving users instant clarity in a single click.

->Users enter their skills (or paste résumé text), and the ML engine predicts:

->Best-matching job roles
->Match percentage
->Strengths & missing skills
->Recommended courses
->A 4-week personalized study roadmap
->Real project ideas to build
->Salary expectations

It is basically an AI Career Coach built using classical ML techniques.

✨ Features
🔍 Smart Recommendation System

TF-IDF + Cosine Similarity to match user skills → job roles

Ranks top N recommended careers

💡 Skill Analysis

Extracts strengths
Identifies missing skills
Prioritizes what to learn first

📚 Personalized Learning Resources

Curated Udemy / Coursera suggestions
Auto-generated based on missing skills

🗓️ 4-Week Personalized Roadmap

A full learning plan
Weekly goals
Practical exercises
Capstone project suggestions

🚀 Mini Projects

Role-based real-world mini project ideas

🎨 Premium Dark Mode UI

Custom CSS
Cards, pills, expanders
Dashboard-like feel

📝 Resume Input Support

User can either type skills OR paste résumé text
App extracts most frequent skill tokens

🛠 Tech Stack
🧠 Machine Learning / NLP
Python
TF-IDF (sklearn)
Cosine Similarity
Text normalization

🗂 Data Processing
pandas
numpy

🎨 Frontend / UI
Streamlit
Custom CSS
Responsive grid layout

📁 Deployment
Streamlit Cloud

Architecture
User Input (skills or resume text)
        ↓
Text Cleaning / Normalization
        ↓
TF-IDF Vectorizer (Feature Extraction)
        ↓
Cosine Similarity (Similarity Scores)
        ↓
Top-N Role Ranking
        ↓
Strength & Gap Analysis
        ↓
Resource Recommendations
        ↓
4-Week Action Plan Generator
        ↓
Mini Project Suggestions
        ↓
Streamlit UI Rendering

🔁 Project Workflow (High Detail)

✍️ User enters skills
🧼 App cleans text
🧠 TF-IDF learns weights for skills
📊 User input converted to vector
📈 Cosine similarity computes match scores
🎯 Top roles ranked and selected
🧩 Strengths & gaps extracted
📚 Resource suggestions fetched
🗓 4-week plan is created dynamically
🚀 Mini-project ideas shown
🎨 UI displays complete results
