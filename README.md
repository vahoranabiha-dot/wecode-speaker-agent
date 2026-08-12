# wecode-speaker-agent
 An AI-powered pipeline that helps the WECode  programming team research potential conference speakers, score their fit against the conference theme, and draft personalized outreach emails --> reducing hours of manual research and writing.

 Problem Statement: Finding and reaching out to conference speakers is manual and time-consuming: researching each person's background, judging whether they fit the conference theme, and writing a personalized (not generic) email takes real hours per speaker. This project automates that pipeline while keeping a human in the loop for final review, and measures how well the automation actually performs against real past decisions.

'''
Architecture diagram: 
User Input (theme + target companies)
                ↓
Research Agent -uses --> Tavily Web Search 
                ↓
            Speaker Profile (validated via Pydantic)
                ↓
Scoring Agent
        ↓
        Fit Score + Reasoning 
                ↓
Email Writer Agent
        ↓
        Draft Email 
Critic Agent --> approved? --> no --> regenrate (loop maximum 3x)
                ↓
                yes 
                ↓
        Saved to Database + Shown in UI
'''

Why multile agents instead of a single prompt:
 Every agent has a single responsibility. The researcher gathers structured information, the scorer evaluates conference fir, the email writer generates outreach, and the critic independently reviews quality. Separating these concerns makes the system easier to imrpove, debug, and test in isolation.

Why real web search instead of relying on LLM's own knowledge: 
If a model is used to answer speaker-background question solely from training data there is a risk to confidence due to incorrect answers. Grounding the researcher agent in live search results turns it into a genuine retireval-augemnted pipeline - closer to how production research agents are actualy built.




Tech Stack:

Language: Python 
LLM: OpenRouter
Search/retrieval: Tavily API
Data Validation: Pydantic
Database: SQLite 
UI: Streamlit
Testing pytest 
CI: GitHub Actions



Database Schema 
speakers -  profile data per speaker (name, role, background, topics)
companies - Company info associated with speakers 
conferences - conference theme/context to be used to scoring 
emails - Drafted outreach emails, versioned across critic revisions 
evaluations - eval set results --> scoring accuracy and email quality over time
agent_runs - Log each pipeline run: raw search results, extracted profile, score + rationale, email draft, critic feedback



Project Phases: 
Phase 1 (Core pipeline) - Research Agent -> Scoring Agent -> Email Writer -> CLI

Phase 2 (Quality & Rigor) - Reviewer loop, hand-labeled evaluation dataset, SQLite persistence.

Phase 3 (Polish) - Streamlit UI, GitHub Actions CI, response caching, deployment.





