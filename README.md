# RakshaAI
RakshaAI is a multilingual cybersecurity assistant designed to help non-tech-savvy users identify phishing and scam attempts delivered through regional languages.



RakshaAI — Regional-Language Scam & Phishing Detector
Omni_CyberTech_1 | Omnikon Hackathon 2026
Overview
RakshaAI is a multilingual cybersecurity assistant designed to help non-tech-savvy users identify phishing and scam attempts delivered through regional languages.
Users can submit suspicious:
SMS or chat messages
Screenshots
Emails
URLs
RakshaAI analyzes the submitted content using multilingual NLP, OCR, phishing-pattern detection, URL analysis, and risk scoring. It then provides an easy-to-understand warning and recommended safety action in the user's preferred language.
Problem
Phishing attacks increasingly use familiar communication channels and regional languages. Users who are not comfortable with cybersecurity terminology may fail to recognize:
Fake or lookalike links
Urgent account/KYC requests
OTP or password requests
Impersonation
Fake rewards and offers
Payment requests
Other social-engineering techniques
Regional-language, transliterated, code-mixed, and screenshot-based content also creates additional detection challenges.
Proposed Solution
RakshaAI follows a hybrid detection approach:
Plain text
User Input
   ↓
Text / Screenshot / URL Extraction
   ↓
Language Identification & Normalization
   ↓
Multilingual NLP + Phishing Rules
   ↓
URL & Threat Analysis
   ↓
Signal Fusion & Risk Scoring
   ↓
Explainable Warning
   ↓
Regional-Language Safety Guidance
The system does not depend on an LLM alone for the security decision. Detection is supported by measurable phishing indicators, NLP/ML analysis, and URL signals.
An explanation layer converts the technical evidence into simple user-facing guidance.
Key Features
1. Multilingual Phishing Detection
Analyzes supported Indian regional languages, English, and code-mixed content.
2. Screenshot & OCR Analysis
Extracts text from screenshots so users do not need to manually type suspicious messages.
3. URL Analysis
Analyzes suspicious URLs for:
Lookalike domains
Suspicious URL structure
Redirect behavior
Domain characteristics
Available reputation/threat-intelligence signals
4. Social-Engineering Detection
Looks for indicators such as:
Urgency
Fear or threats
Impersonation
Credential requests
OTP requests
Payment requests
Fake rewards
KYC/account-update requests
5. Risk Classification
The system provides an interpretable risk level:
LOW — Few suspicious indicators
MEDIUM — Potentially suspicious; user should verify
HIGH — Strong phishing/scam indicators detected
6. Explainable Warnings
Instead of only displaying:
"Phishing detected"
RakshaAI explains why the message is suspicious and what the user should do next.
Example:
🔴 HIGH RISK — Possible phishing attempt
Reasons:
Creates urgency
Requests sensitive information
Contains a suspicious link
May impersonate a trusted organization
Recommended action: Do not click the link or share OTP/PIN/password. Verify through the organization's official website or app.
7. Regional-Language Guidance
Warnings and safety instructions can be presented in the user's preferred language using simple, non-technical wording.
MVP Scope
The initial MVP focuses on:
Regional-language and English text analysis
Screenshot upload and OCR
Suspicious URL analysis
Hybrid phishing/scam classification
Low/Medium/High risk scoring
Explainable warnings
Regional-language safety guidance
Basic user feedback.
