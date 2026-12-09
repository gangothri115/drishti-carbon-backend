# 🌱 Drishti Carbon Coach

### AI-Powered Carbon Footprint Tracking and Reduction Assistant

## 📌 About the Project

**Drishti Carbon Coach** is an AI-powered carbon footprint tracking application designed to help individuals, students, families, and campuses understand their environmental impact and make sustainable lifestyle choices.

The application calculates carbon dioxide equivalent (CO₂e) emissions from everyday activities such as transportation, electricity consumption, food consumption, and waste generation.

It combines Python-based emission calculation tools with Google's Agent Development Kit (ADK) and Gemini 2.5 Flash to provide an interactive AI carbon coach.

Users can report their daily activities through natural-language conversations, track their carbon footprint, view emission summaries, and receive personalised recommendations to reduce their environmental impact.

## 🎯 Problem Statement

Everyday activities contribute to greenhouse gas emissions, but individuals often lack an easy way to understand and measure their personal carbon footprint.

People may not know:
- How much carbon their daily transportation produces.
- How electricity consumption contributes to emissions.
- How food choices affect their environmental footprint.
- How waste treatment methods influence emissions.
- What practical steps they can take to reduce their carbon impact.

## 💡 Our Solution

Drishti Carbon Coach provides an AI-powered platform that converts everyday activity information into estimated carbon emissions.

The system:
1. Accepts activity information through natural-language conversations.
2. Identifies the activity category and required quantities.
3. Calls specialised Python calculation tools.
4. Calculates emissions using configured emission factors.
5. Records activities and their emission values.
6. Generates daily, weekly, and monthly summaries.
7. Provides recommendations based on logged activities.

---

## ✨ Key Features

### 1. AI-Powered Carbon Coach

- Built using Google ADK.
- Powered by Gemini 2.5 Flash.
- Understands natural-language activity descriptions.
- Identifies the appropriate carbon calculation tool.
- Requests missing information instead of assuming quantities.
- Provides simple and understandable responses.

### 2. Transportation Emission Tracking

Calculates emissions based on distance travelled and transportation mode.

Supported transportation modes:
- Petrol bike.
- Petrol car.
- Bus.
- Train.
- Metro.

The system records the distance, transportation mode, emission factor, and calculated CO₂e emissions.

### 3. Electricity Emission Tracking

Calculates emissions based on electricity consumption.

- Accepts electricity consumption in kWh.
- Uses the configured electricity emission factor.
- Records consumption and calculated emissions.

### 4. Food Carbon Footprint Tracking

Calculates estimated emissions based on food type and quantity.

Supported food categories:
- Rice.
- Vegetables.
- Chicken.
- Mutton.

The system accepts quantities in grams and can convert kilogram quantities into grams through the AI agent.

### 5. Waste Emission Tracking

Tracks emissions associated with organic waste treatment.

Supported waste treatment methods:
- Organic composting.
- Organic landfill.

The system considers waste quantity and treatment method when calculating emissions.

### 6. Carbon Footprint Summary

Provides emission summaries for:
- Daily activities.
- Weekly activities.
- Monthly activities.

Summary information includes total emissions and category-wise emission breakdowns.

### 7. Carbon Dashboard Analytics

Provides dashboard information through dedicated API endpoints.

Features include:
- Total carbon emissions.
- Category-wise emission breakdown.
- Highest emission category.
- Monthly emission trends.
- Weekly emission trends.

### 8. Carbon Reduction Recommendations

Provides suggestions based on recorded activities and emission summaries.

The objective is to help users identify high-emission activities and make more sustainable choices.

### 9. Activity Logging

Records activity details along with calculated emissions.

Logged information includes:
- Activity category.
- Activity-specific details.
- Emission factor.
- Emission factor source.
- Calculated emissions in kg CO₂e.

### 10. REST API Integration

The FastAPI backend provides endpoints for:
- AI chatbot interactions.
- Carbon summaries.
- Dashboard data.
- Weekly and monthly trends.
- Category breakdowns.
- Carbon reduction recommendations.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| AI Agent Framework | Google Agent Development Kit (ADK) |
| Large Language Model | Gemini 2.5 Flash |
| Backend Framework | FastAPI |
| API Server | Uvicorn |
| Data Validation | Pydantic |
| Frontend Integration | REST API |
| Data Storage | Activity logging implementation |
| Testing | Pytest |
| Version Control | Git |
| Repository Hosting | GitHub |

---

## 🏗️ System Architecture

```text
                 USER
                   |
                   v
          NATURAL LANGUAGE INPUT
                   |
                   v
            FASTAPI BACKEND
                   |
                   v
          GOOGLE ADK AI AGENT
             GEMINI 2.5 FLASH
                   |
                   v
          ACTIVITY IDENTIFICATION
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
   TRANSPORT   ELECTRICITY    FOOD
       |           |           |
       v           v           v
   EMISSION    EMISSION     EMISSION
   CALCULATOR  CALCULATOR   CALCULATOR
       |           |           |
       +-----------+-----------+
                   |
                   v
             WASTE TRACKING
                   |
                   v
          EMISSION CALCULATION
                   |
                   v
             ACTIVITY LOGGER
                   |
                   v
          CARBON SUMMARY ENGINE
                   |
          +--------+---------+
          |        |         |
          v        v         v
       SUMMARY  DASHBOARD  REDUCTION
       ANALYTICS  TRENDS    ADVICE
          |        |         |
          +--------+---------+
                   |
                   v
             API RESPONSE
                   |
                   v
             USER INTERFACE
```

---

## 📂 Project Structure

```text
drishti-carbon-backend/
│
├── agents/
│   ├── __init__.py
│   ├── coach_agent.py
│   └── tracker_agent.py
│
├── data/
│   └── emission_factors.json
│
├── evaluations/
│   └── test_cases.json
│
├── tools/
│   ├── __init__.py
│   ├── activity_logger.py
│   ├── carbon_calculator.py
│   ├── food_calculator.py
│   ├── reduction_tips.py
│   ├── summary.py
│   └── waste_calculator.py
│
├── agent.py
├── api.py
├── __init__.py
├── requirements.txt
│
├── test_calculator.py
├── test_dashboard_data.py
├── test_food.py
├── test_logger.py
├── test_reduction.py
├── test_summary.py
├── test_transport.py
└── test_waste.py
```

### Important Files and Directories

| File / Directory | Description |
|---|---|
| `agent.py` | Defines the main AI carbon coach and its callable tools. |
| `api.py` | Implements the FastAPI application and REST endpoints. |
| `agents/` | Contains specialised agent modules for coaching and tracking. |
| `tools/carbon_calculator.py` | Calculates transportation and electricity emissions. |
| `tools/food_calculator.py` | Calculates food-related emissions. |
| `tools/waste_calculator.py` | Calculates organic waste emissions. |
| `tools/activity_logger.py` | Records activities and their emissions. |
| `tools/summary.py` | Generates carbon summaries, dashboard data, and emission trends. |
| `tools/reduction_tips.py` | Generates carbon reduction recommendations. |
| `data/emission_factors.json` | Stores configured emission factor information. |
| `evaluations/test_cases.json` | Contains AI agent evaluation test cases. |
| `test_*.py` | Contains automated tests for calculation and application functionality. |

---

## 🔄 How the System Works

### Step 1: User Activity Input

The user reports an everyday activity through the AI chat interface.

Example:

```text
I travelled 15 km by petrol bike today.
```

### Step 2: AI Activity Understanding

The Gemini-powered agent identifies:
- Activity category: Transportation.
- Distance: 15 km.
- Transportation mode: Petrol bike.

If required information is missing, the agent asks the user for clarification.

### Step 3: Tool Selection

The agent selects the corresponding Python function.

For transportation, it invokes:

```python
track_transport(distance_km, mode)
```

### Step 4: Carbon Emission Calculation

The relevant calculation module uses the configured emission factor to calculate estimated emissions.

The general calculation is:

```text
Carbon Emissions =
Activity Quantity × Emission Factor
```

The result is expressed in kg CO₂e.

### Step 5: Activity Logging

The application records the activity details and calculated emissions.

### Step 6: Carbon Analytics

The summary module processes logged activities to generate:
- Daily summaries.
- Weekly summaries.
- Monthly summaries.
- Category-wise emission totals.
- Emission trends.

### Step 7: Reduction Recommendations

The AI carbon coach provides suggestions based on the user's recorded activities to encourage more sustainable behaviour.

---

## 🔌 API Documentation

The backend is built using FastAPI.

### Base URL

```text
http://localhost:8000
```

### Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Checks API status. |
| POST | `/api/chat` | Sends a message to the AI carbon coach. |
| GET | `/api/summary` | Retrieves daily, weekly, or monthly summaries. |
| GET | `/api/dashboard` | Retrieves dashboard information. |
| GET | `/api/monthly-trend` | Retrieves monthly emission trends. |
| GET | `/api/weekly-trend` | Retrieves weekly emission trends. |
| GET | `/api/category-breakdown` | Retrieves category-wise emissions. |
| GET | `/api/reductions` | Retrieves carbon reduction recommendations. |

### Chat API Example

**POST**

```text
/api/chat
```

Request:

```json
{
  "message": "I travelled 10 km by bus",
  "user_id": "web_user"
}
```

Example response structure:

```json
{
  "response": "Your activity has been processed...",
  "session_id": "session_identifier",
  "user_id": "web_user"
}
```

The actual response depends on the AI agent and activity-processing result.

### Carbon Summary API

**GET**

```text
/api/summary?period=week
```

Supported periods:
- `day`
- `week`
- `month`

### Monthly Trend API

**GET**

```text
/api/monthly-trend?months=6
```

The number of months must be between 1 and 24.

### Weekly Trend API

**GET**

```text
/api/weekly-trend
```

### Category Breakdown API

**GET**

```text
/api/category-breakdown
```

### Carbon Reduction API

**GET**

```text
/api/reductions?period=week
```

---

## 💻 Installation and Setup

### Prerequisites

Install the following:

- Python 3.10 or later.
- pip.
- Google Gemini API key.
- Git.

### Step 1: Clone the Repository

```bash
git clone https://github.com/gangothri115/drishti-carbon-backend.git
```

### Step 2: Navigate to the Project

```bash
cd drishti-carbon-backend
```

### Step 3: Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies

Install the required packages used by the backend:

```bash
pip install fastapi uvicorn google-adk google-genai pydantic
```

The repository's `requirements.txt` should also be populated with the complete tested dependency list.

### Step 5: Configure Gemini API Access

Create a Google AI API key and configure it as an environment variable.

```bash
export GOOGLE_API_KEY="YOUR_GOOGLE_API_KEY"
```

Do not commit API keys or other credentials to GitHub.

### Step 6: Start the FastAPI Backend

The backend uses package-relative imports. Run it as a Python package from its parent directory, using the actual importable package name of the project folder.

For example, if the project folder is named `drishti_carbon_backend`:

```bash
cd ..
python -m uvicorn drishti_carbon_backend.api:app --reload --port 8000
```

### Step 7: Open API Documentation

Visit:

```text
http://localhost:8000/docs
```

FastAPI provides interactive API documentation for testing the available endpoints.

---

## 🧪 Testing

The project includes automated tests covering the main calculation and application modules.

Available test files:

| Test File | Testing Area |
|---|---|
| `test_calculator.py` | Carbon calculation logic. |
| `test_transport.py` | Transportation emissions. |
| `test_food.py` | Food emissions. |
| `test_waste.py` | Waste emissions. |
| `test_logger.py` | Activity logging. |
| `test_summary.py` | Carbon summaries. |
| `test_dashboard_data.py` | Dashboard data. |
| `test_reduction.py` | Carbon reduction recommendations. |

Run the tests using:

```bash
python -m pytest -v
```

---

## 🔐 Environmental and Accuracy Considerations

Carbon footprint calculations depend on emission factors and assumptions.

The application explicitly distinguishes between different emission-factor sources:

- Petrol bike, petrol car, and electricity factors are illustrative placeholders.
- Food factors are global averages.
- Waste factors are published reference estimates.
- Food and waste emission factors may vary depending on region and conditions.

The application is intended for carbon awareness and estimation, not certified greenhouse gas accounting.

---

## 🚀 Future Enhancements

Potential improvements include:

- More transportation categories.
- Additional food and waste categories.
- Location-specific emission factors.
- Integration with electricity consumption data.
- Advanced carbon footprint visualisations.
- Personalised sustainability goals.
- Campus-level carbon footprint analytics.
- AI-powered sustainability challenges.
- Historical activity comparison.
- More comprehensive agent evaluation.

---

## 🌍 Project Impact

Drishti Carbon Coach encourages individuals and communities to understand their environmental impact.

By turning everyday activities into measurable carbon footprint information, the platform promotes:

- Environmental awareness.
- Responsible transportation choices.
- Energy conservation.
- Sustainable food habits.
- Responsible waste management.
- Long-term carbon reduction practices.

---

## 👥 Contributors

Developed collaboratively as an AI-powered carbon footprint tracking and reduction project.

---

## 📄 License

No license has been specified in the repository. Add an appropriate license before distributing or reusing the project.

---

### 🌱 Drishti Carbon Coach

**Measure Your Impact. Understand Your Footprint. Build a Greener Future.**

