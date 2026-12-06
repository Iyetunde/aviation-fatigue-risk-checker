# AI Assisted Aviation Fatigue Risk Checker

## Project Overview

The AI Assisted Aviation Fatigue Risk Checker is a Python based prototype developed to explore how data analysis and artificial intelligence can support cabin crew fatigue risk assessment and aviation safety awareness.

Inspired by my operational experience in the aviation industry, this project examines how factors such as duty duration, flight sectors, rest periods, sleep hours, early morning reporting, night duties and consecutive working days can contribute to crew fatigue risk.

The prototype combines rule based fatigue scoring, roster data analysis and OpenAI API integration to generate contextual fatigue explanations and practical mitigation recommendations.

## Project Objectives

* Explore how Python can support aviation fatigue risk assessment.
* Analyse operational factors that may contribute to cabin crew fatigue.
* Identify potential fatigue risk indicators and protective factors.
* Apply data analysis to crew roster information.
* Explore the use of AI generated explanations to support fatigue awareness and decision making.

## Key Features

### 1. Fatigue Risk Scoring

The interactive assessment collects information including:

* Hours of sleep in the last 24 hours.
* Scheduled duty hours.
* Number of flight sectors.
* Rest hours before duty.
* Weekly duty hours.
* Consecutive duty days.
* Early morning reporting.
* Standby callouts.
* Night duties.

A rule based scoring mechanism assigns points to identified risk factors and classifies the assessment into four categories:

* Low
* Medium
* High
* Critical

### 2. Crew Roster Analysis

Using Python and pandas, the project analyses roster data to calculate:

* Daily duty duration.
* Number of flight sectors.
* Early morning reporting patterns.
* Night duty patterns.
* Fatigue risk scores.
* Identified risk factors.
* Protective factors.

The notebook includes Python code using pandas to explore crew roster information and assess operational factors that may contribute to fatigue risk. These include duty duration, flight sectors and working patterns. The roster data used in the original notebook is embedded in the notebook rather than provided as a separate CSV file.

### 3. OpenAI API Integration

The project integrates the OpenAI API to generate contextual explanations of fatigue assessment results.

The AI component explores how to communicate:

* Operational risk summaries.
* Contributing fatigue factors.
* Safety considerations.
* Practical fatigue mitigation recommendations.
* Supportive messages for crew members.

The AI generated output is intended to support fatigue awareness and does not independently determine crew fitness for duty.

## Technology Stack

* Python
* Jupyter Notebook
* Pandas
* OpenAI API
* CSV data processing

## How It Works

1. The user provides operational and fatigue related information.
2. Python applies predefined scoring rules to assess potential fatigue risk.
3. Roster data can be analysed to calculate daily duty patterns and identify contributing factors.
4. The assessment produces a fatigue score and risk classification.
5. The OpenAI API generates a contextual explanation and practical recommendations.

## Learning Outcomes

Developing this project strengthened my practical understanding of:

* Python programming and conditional logic.
* Data manipulation and analysis using pandas.
* Rule based risk assessment.
* OpenAI API integration.
* Aviation fatigue risk awareness.
* Applying automation to operational risk management.

It also demonstrated how my aviation experience could inform practical technology projects addressing safety and operational challenges.

## Important Limitations

This project is an educational prototype and is not an approved airline Fatigue Risk Management System (FRMS).

The scoring thresholds are predefined within the code and have not been established as a validated regulatory model. The results should not be interpreted as a formal determination of crew fitness for duty or regulatory compliance.

Operational deployment would require further validation against applicable aviation regulations, scientific fatigue models, airline procedures and approved fatigue risk management processes.

AI generated recommendations should always be subject to appropriate human review.

## Data and Privacy

The project uses roster data for demonstration and analysis. No identifiable crew or confidential airline operational information should be uploaded to this public repository.

Users should provide anonymised sample data when testing the roster analysis component.
The project uses anonymised roster data for demonstration and analysis. No personally identifiable crew information is included.

## Future Development

Potential improvements include:

* Developing a user friendly web application.
* Improving fatigue scoring through validated fatigue models.
* Adding visual dashboards for roster analysis.
* Expanding roster level trend analysis.
* Improving data validation and reporting.

## Author

Developed by Iyetunde Sandra Adeyemi.

This project reflects my interest in the intersection of aviation safety, Python programming, artificial intelligence and operational risk management.
