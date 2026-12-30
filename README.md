# AI-Powered Conversational Restaurant and Recipe Recommendation System

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-5.23.3-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Intent_Classification-8A2BE2?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Recommendation_System-009688?style=for-the-badge)

## Overview

This project explores the development of an interactive conversational
food recommendation system using Python, natural language processing
and Gradio.

The application enables users to discover restaurants and recipes
through natural language interactions, manage food-related records
and explore recommendations based on individual preferences.

The project combines conversational intent classification,
structured data processing, preference-based ranking and an
interactive web interface.

## Problem Statement

Traditional restaurant and recipe discovery platforms often require
users to navigate multiple filters and manually compare numerous
options.

Users may have specific requirements involving cuisine, dining
atmosphere, location, budget, dietary preferences and preparation time.

This project explores how a conversational interface can simplify
food discovery by interpreting user requests and retrieving relevant
information from structured datasets.

## Project Objectives

- Develop an interactive food recommendation chatbot.
- Classify natural language requests into predefined intents.
- Extract dining preferences from conversational input.
- Integrate structured restaurant and recipe datasets.
- Implement preference-based restaurant ranking.
- Provide database management through an interactive interface.
- Present recommendations in a readable conversational format.
- Explore integration with multi-agent recommendation workflows.

## Key Features

### 1. Conversational Chatbot

An interactive Gradio interface that allows users to communicate
with the recommendation system using natural language.

### 2. Intent Classification

The chatbot supports five primary intent categories.

| Intent | Description |
|---|---|
| Restaurant Search | Discover restaurants based on user requests |
| Recipe Search | Retrieve available recipes |
| Add Restaurant | Guide users to restaurant registration |
| Add Recipe | Guide users to recipe registration |
| General Query | Provide general chatbot assistance |

### 3. Restaurant Recommendation Engine

The enhanced restaurant search function supports:

- Cuisine-based filtering
- Atmosphere keyword matching
- Rating-based ranking
- Missing-value handling
- Restaurant name deduplication
- Top-K recommendation generation
- Recommendation match explanations

### 4. Recipe Discovery

The recipe dataset provides structured culinary information,
including:

- Recipe name
- Cuisine
- Ingredients
- Preparation time
- Cooking time
- Total preparation duration
- Serving information
- Cooking instructions

### 5. Database Management

The application uses structured JSON datasets and in-memory
Python collections to manage restaurant and recipe information.

The Gradio interface includes dedicated forms for adding new
restaurants and recipes.

### 6. Interactive User Interface

The application contains four primary navigation tabs.

| Tab | Functionality |
|---|---|
| Chat | Conversational restaurant and recipe discovery |
| Add Restaurant | Register new restaurant information |
| Add Recipe | Register new recipe information |
| About | Application overview and user guidance |

## System Architecture

```mermaid
flowchart TD

    A[User] --> B[Gradio Web Interface]

    B --> C[Chat Interface]
    B --> D[Add Restaurant]
    B --> E[Add Recipe]
    B --> F[About]

    C --> G[Intent Classification]

    G --> H[Restaurant Search]
    G --> I[Recipe Search]
    G --> J[General Assistance]

    K[Restaurant JSON Dataset] --> L[Restaurant Database]
    M[Recipe JSON Dataset] --> N[Recipe Database]

    D --> L
    E --> N

    L --> H
    N --> I

    H --> O[Restaurant Results]
    I --> P[Recipe Results]

    L --> Q[Enhanced Restaurant Search]
    Q --> R[Cuisine Filtering]
    R --> S[Atmosphere Matching]
    S --> T[Rating Based Ranking]
    T --> U[Top K Recommendations]

    O --> V[Response Formatting]
    P --> V
    J --> V

    V --> W[Chatbot Response]
    U --> X[Notebook Recommendation Output]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Gradio | Interactive chatbot interface |
| Jupyter Notebook | Development and experimentation |
| JSON | Structured data storage |
| Regular Expressions | Keyword and preference matching |
| NLP | Natural language intent classification |
| IPython | Formatted recommendation visualization |
| Requests | Local server connectivity testing |
| IBM Skills Network Labs | Development environment |

## Dataset Overview

The application integrates structured restaurant and recipe datasets.

| Dataset | Records |
|---|---:|
| Restaurants | 210 |
| Recipes | 109 |
| Total Integrated Records | 319 |

An additional dataset containing 10 user reviews is available
for future review-driven recommendation experiments.

### Restaurant Data Attributes

| Attribute | Description |
|---|---|
| name | Restaurant name |
| location | Restaurant location |
| food_style | Cuisine classification |
| rating | Restaurant rating |
| price_range | Dining price tier |
| signatures | Signature dishes |
| vibe | Dining atmosphere |
| environment | Restaurant environment |
| shortcomings | Identified limitations |
| itemId | Restaurant identifier |

### Recipe Data Attributes

| Attribute | Description |
|---|---|
| id | Recipe identifier |
| name | Recipe name |
| cuisine | Cuisine category |
| servings | Number of servings |
| prep_time | Preparation duration |
| cook_time | Cooking duration |
| total_time | Total duration |
| ingredients | Required ingredients |
| directions | Cooking instructions |
| image_description | Description of the food image |

## Recommendation Methodology

The enhanced restaurant search function uses a rule-based
filtering and ranking approach.

### Step 1 — Query Processing

The user request is normalized and analyzed to identify
supported cuisine and atmosphere preferences.

### Step 2 — Cuisine Filtering

Restaurant records are filtered according to the requested
cuisine category.

### Step 3 — Atmosphere Matching

The system searches restaurant descriptions for relevant
atmosphere keywords.

| Preference | Example Keywords |
|---|---|
| Peaceful | Quiet, calm, serene, relaxing |
| Romantic | Intimate, elegant, candlelit, cozy |
| Family | Family, friendly, children, kids |

### Step 4 — Ranking

Restaurant candidates are prioritized according to:

1. Number of matched atmosphere preferences
2. Restaurant rating

### Step 5 — Result Optimization

The highest-ranked entry for each restaurant name is retained
to reduce repeated names in the recommendation list.

### Step 6 — Response Generation

The selected recommendations are formatted with their cuisine,
location, rating, price tier and matched atmosphere preferences.

## Sample User Interactions

### Restaurant Recommendation

**User Query**

> Recommend five Japanese restaurants with a peaceful atmosphere
> for a romantic dinner.

**Example output from the initial chatbot test**

| Restaurant | Cuisine | Location | Price Tier |
|---|---|---|---|
| The Golden Gyoza | Japanese | Gardena | 4 |
| Miso Hungry | Japanese | Sawtelle | 2 |
| Sakura Skies | Japanese | Torrance | 4 |
| Silver Lake Ramen Loft | Japanese | Silver Lake | 3 |
| The Golden Gyoza | Japanese | Northridge | N/A |

The initial results demonstrate cuisine-based retrieval.
The enhanced ranking function introduces atmosphere matching
and restaurant name deduplication.

### Recipe Recommendation

**Example Query**

> Can you recommend some delicious Italian recipes that are
> easy to prepare at home?

**Sample Recipe Record**

| Attribute | Value |
|---|---|
| Recipe | Classic Margherita Pizza |
| Cuisine | Italian |
| Preparation Time | 20 minutes |

### Additional Test Queries

- Recommend Japanese restaurants with a relaxing atmosphere.
- Find highly rated Italian restaurants.
- Suggest vegetarian dinner recipes.
- Recommend restaurants suitable for family dining.
- Show me some Indian recipes.
- I would like to add a new restaurant.
- Help me add a new recipe.

## Application Interface

The chatbot is designed around a conversational workflow
supported by dedicated data management forms.

### Chat Interface

Users can submit food-related requests and receive structured
responses.

### Add Restaurant

Users can enter restaurant information through a dedicated form.

### Add Recipe

Users can register recipes and associated culinary information.

### About

Provides an overview of the application's purpose and features.

## Installation and Setup

### Prerequisites

- Python 3.12
- Jupyter Notebook or JupyterLab
- Gradio 5.23.3
- Required JSON datasets
- Additional dependencies specified in the notebook

### 1. Clone the Repository

```bash
git clone https://github.com/ANUKSHA2004/AI-Food-Recommendation-Chatbot.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Food-Recommendation-Chatbot
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### 5. Install Core Dependencies

```bash
pip install gradio==5.23.3 jupyterlab requests ipython
```

Install any additional dependencies required by the notebook
and configure authorized cloud credentials if applicable.

### 6. Launch JupyterLab

```bash
jupyter lab
```

### 7. Execute the Notebook

Open the chatbot notebook and execute the cells in sequence.

Ensure the following dataset files are available in the
notebook's working directory:

- structured_restaurant_data.json
- augmented_food_recipe.json

### 8. Launch the Gradio Interface

```python
demo.launch(
    share=False,
    inline=True,
    debug=False,
    show_error=True,
    prevent_thread_lock=True
)
```

## Testing and Validation

The following results were observed during development
in IBM Skills Network Labs.

| Test | Result |
|---|---|
| Gradio Interface Initialization | Passed |
| Local Server Connectivity | HTTP 200 |
| Interface Tab Verification | 4 tabs detected |
| Restaurant Dataset Integration | 210 records loaded |
| Recipe Dataset Integration | 109 records loaded |
| Restaurant Request Recognition | Passed |
| Recipe Request Recognition | Passed |
| Japanese Restaurant Retrieval | Results returned |
| Enhanced Restaurant Ranking | Sample output generated |
| End-to-End Recipe Retrieval | Pending verification |
| Multi-Agent Workflow Integration | Pending verification |

These results represent functional development checks.
Recommendation accuracy has not been formally benchmarked.

## Current Limitations

- The enhanced ranking function is tested separately in the notebook.
- Keyword-based matching may miss contextual or implicit preferences.
- Atmosphere information may be unavailable for some restaurants.
- Restaurant name deduplication may exclude distinct branches.
- In-memory database changes require persistence for long-term storage.
- Full cloud-based multi-agent execution requires further validation.

## Future Enhancements

- Semantic search using sentence embeddings
- ChromaDB vector database integration
- Retrieval-Augmented Generation (RAG)
- Multi-agent recommendation orchestration
- Conversational memory
- Personalized user profiles
- Dietary preference filtering
- Recipe preparation-time filtering
- Persistent database integration
- Recommendation evaluation metrics
- User feedback analytics
- Cloud deployment

## Learning Outcomes

This project provides practical experience in:

- Conversational AI application development
- Natural language intent classification
- Preference extraction
- Recommendation system engineering
- Structured data integration
- Interactive interface development
- Data preprocessing and validation
- Ranking algorithm implementation
- Application testing and debugging

## Author

### K. Anuksha

**M.Tech in Data Science**  
SRM Institute of Science and Technology  
Kattankulathur, Tamil Nadu, India
