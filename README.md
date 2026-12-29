
# FitBuddy Fitness Chatbot

An interactive, rule-based fitness chatbot developed using Python and Natural Language Processing (NLP) techniques. FitBuddy recognises user intentions, maintains conversational context and provides predefined responses tailored to selected fitness goals.

## Features

- Interactive text-based conversation
- Personalised responses using the user's name and selected goal
- Regex-based intent recognition
- Natural language text preprocessing
- Structured fitness-related response categories
- Goal switching during conversations
- Fallback responses for unrecognised inputs
- Conversation simulation and test cases

## Technical Implementation

### Rule-Based Intent Recognition

Regular expressions are used to identify user intentions by matching input against predefined patterns. This allows the chatbot to recognise different ways of expressing similar requests without requiring users to enter exact phrases.

### External Intent Dataset

Chatbot intents, patterns and responses are stored in an external JSON file. Python dictionaries are constructed to associate intent tags with response categories and predefined replies. Separating conversational data from application logic improves maintainability and allows new intents to be added without substantially modifying the main code.

### Natural Language Preprocessing

User input undergoes lowercase conversion, punctuation removal, tokenisation and stop-word removal. NLTK's WordNet lemmatiser and Porter stemmer are used to reduce variations in word forms, improving the consistency of intent matching.

### Contextual Conversation State

A dictionary maintains the user's name, selected fitness goal and associated intent tag throughout the conversation. This allows subsequent responses to consider previously supplied information and provide context-specific replies.

### Fallback Mechanisms

Alternative preprocessing functions are implemented for situations where NLTK or its required language resources are unavailable. Default responses also handle unrecognised inputs, allowing the conversation to continue when no predefined pattern matches.

### Conversation Flow Management

The main chatbot function coordinates user registration, goal selection, follow-up requests, goal switching and conversation termination through conditional logic and menu-based interaction.

### Testing and Validation

A conversation simulation function runs predefined sequences of user inputs without requiring manual interaction. Test cases evaluate intent recognition, spelling variations, invalid inputs, goal switching and conversation state management.

## Technologies Used

- Python
- Jupyter Notebook
- NLTK
- JSON
- Regular Expressions (Regex)
- Python Dictionaries and Data Structures

## Project Structure

- `FitBuddy.ipynb` - Main chatbot implementation, preprocessing and test cases
- `intents.json` - Structured intent patterns, categories and responses

## Getting Started

1. Clone or download this repository.
2. Ensure Python is installed.
3. Install the required packages:

       pip install notebook nltk

4. Launch Jupyter Notebook:

       jupyter notebook

5. Open `FitBuddy.ipynb`.
6. Run the notebook cells sequentially to initialise the chatbot and begin interacting with it.

## Development Background

Developed as part of my BSc Computer Science degree to explore natural language processing, pattern matching, structured data handling and conversational application development.

## Limitations

FitBuddy is a rule-based educational prototype rather than a trained machine learning model or a medical or nutritional advisory system. Responses are restricted to predefined intents and conversational rules.
