# Speech-Based Conversational Recipe Recommendation Agent

A task-oriented spoken dialogue system (TOSDS) that helps users discover recipes through natural language interaction. Built with MARBEL dialogue management, custom BERT-based NLU, and intelligent filtering capabilities.

---

## 👥 Team

- **Baris Kaban** - b.kaban@student.vu.nl
- **Goktug Yildirim** - g.yildirim2@student.vu.nl
- **Danila Popusoi** - d.popusoi@student.vu.nl
- **Murat Gundogan** - m.gundogan2@student.vu.nl
- **Romaissa Bezghout** - r.bezghout@student.vu.nl

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [NLU Performance](#nlu-performance)
- [Usage Examples](#usage-examples)
- [Installation & Setup](#installation--setup)
- [User Study Results](#user-study-results)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## 🎯 Overview

This project implements a conversational agent capable of recommending recipes based on user preferences expressed through natural language. Unlike open-domain chatbots, our system operates as a task-oriented dialogue system with explicit intent recognition, slot filling, and dialogue state tracking.

### Key Objectives

- Build a multi-turn conversational recipe recommendation system
- Support both inclusion and exclusion of ingredients, cuisines, and dietary restrictions
- Implement custom intent and slot classification using BERT
- Maintain transparent system behavior through comprehensive logging
- Deliver a pilot-ready agent suitable for user studies

---

## ✨ Features

### Core Functionality

- **Natural Language Understanding**: Custom BERT-based classifier for intent recognition and slot extraction
- **Multi-turn Dialogue**: Maintains conversation context across multiple interactions
- **Inclusion Filtering**: Add desired ingredients, cuisines, or dietary restrictions
- **Exclusion Filtering**: Remove unwanted ingredients or cuisines (e.g., "no garlic", "without chicken")
- **Dynamic Updates**: Real-time recipe list updates based on active constraints
- **Constraint Management**: Remove individual filters or clear all filters at once
- **Recipe Selection**: Choose specific recipes from recommendations by number

### Advanced Capabilities

- Multiple simultaneous exclusions
- Individual exclusion removal
- Dialogue restart functionality
- Rich UI with recipe images, preparation time, and serving information
- Comprehensive logging for debugging and analysis

---

## 🏗️ System Architecture

### Conversational Flow

```
User Input (Speech/Text)
    ↓
Intent Recognition & Slot Filling
    ↓
MARBEL Dialogue Pattern Matching
    ↓
Knowledge Representation Update
    ↓
Action Selection & Execution
    ↓
System Response (Speech + Visual)
```

### Technology Stack

- **Dialogue Management**: MARBEL conversation patterns
- **NLU**: Custom BERT-based classifier
- **Knowledge Representation**: Prolog-based reasoning
- **Backend**: Python
- **Frontend**: Custom UI with recipe visualization
- **ASR**: Whisper (with Dialogflow fallback)

---

## 📊 NLU Performance

### Intent Classification

- **Overall Accuracy**: 89.3%
- **Weighted F1-score**: 0.89
- **Macro F1-score**: 0.85

#### Top Performing Intents

| Intent | F1-Score | Samples |
|--------|----------|---------|
| `addFilter` | 0.96 | 917 |
| `checkCapability` | 0.96 | 101 |
| `farewell` | 0.95 | 100 |
| `greeting` | 0.93 | 100 |

### Slot Classification

- **Overall Accuracy**: 98.4%
- **Weighted F1-score**: 0.98
- **BIO Tagging F1-score**: 0.98

#### Slot Performance by Type

| Slot Type | F1-Score |
|-----------|----------|
| `recipe` | 0.93 |
| `dietaryRestriction` | 0.91 |
| `cuisine` | 0.91 |
| `ingredient` | 0.89 |

### Model Checkpoint

The trained model is available at:  
[Download Model](https://drive.google.com/file/d/1hA6I3CTXnhVXeObN1ZV8Z9ngpmpwAwVi/view)

---

## 💬 Usage Examples

### Basic Interaction

```
User: "Hello"
Agent: "Hi! I'm a recipe recommendation agent. How can I help you today?"

User: "Can you recommend me something?"
Agent: "Here are three recipes you might like..."
```

### Inclusion Filters

```
User: "I want something with chicken"
Agent: "I found recipes with chicken. Would you like to exclude anything?"
```

### Exclusion Filters

```
User: "No garlic"
Agent: "I removed recipes containing garlic. Here are the updated results."

User: "I don't want pasta"
Agent: "Excluding pasta-based recipes. Updated recommendations ready."
```

### Constraint Management

```
User: "Remove chicken"
Agent: "Removed the chicken filter. Showing broader results."

User: "Clear all filters"
Agent: "All filters cleared. Showing all available recipes."

User: "Restart"
Agent: "Conversation restarted. How can I help you find a recipe?"
```

### Recipe Selection

```
User: "Select recipe number three"
Agent: [Displays detailed recipe information]
```

---

## 🚀 Installation & Setup

### Prerequisites

- Python 3.8+
- Node.js (for frontend components)
- MARBEL dialogue management framework
- SWI-Prolog

### Installation

```bash
# Clone the repository
git clone [repository-url]
cd recipe-recommendation-agent

# Install Python dependencies
pip install -r requirements.txt

# Install Node dependencies
npm install

# Download the trained NLU model
# Place the model file in the appropriate directory
```

### Running the Agent

```bash
# Standard mode (with Dialogflow)
python run-eis.py

# With custom NLU and Whisper ASR (experimental)
python run-eis.py --use-nlu --use-whisper
```

**Note**: The `--use-nlu --use-whisper` mode is fully implemented but uses Dialogflow as a fallback due to timing synchronization issues between Whisper ASR and the NLU component during live execution.

---

## 📈 User Study Results

### Study Setup

- **Participants**: Peer reviewers from the course
- **Tasks**: Recipe discovery, filter application, constraint modification, dialogue restart
- **Data Collection**: Interaction logs, observational notes, qualitative feedback

### Key Findings

**Quantitative Results**
- Task success rate: **100%**
- Dialogue failures: **0**
- Response latency: Within acceptable conversational bounds

**Qualitative Insights**
- ✅ Intuitive dialogue flow
- ✅ Clear exclusion feedback
- ✅ Effective restart functionality
- ⚠️ Some utterances require precise phrasing
- ⚠️ Complex constraint combinations may benefit from additional clarification prompts

### Sample Interactions from Study

#### Demo Run 1: Inclusion & Exclusion
```
User: "Hello"
User: "I want something with chicken."
User: "No garlic."
User: "Recommend me something."
User: "Yes."
```
✅ All constraints correctly applied and recommendations updated

#### Demo Run 2: Constraint Changes & Restart
```
User: "Can you recommend me something with lettuce?"
User: "I want vegetarian food."
User: "I want garlic."
User: "Remove garlic."
User: "Restart."
```
✅ Sequential constraints handled correctly, removal and restart successful

---

## 🔮 Future Improvements

### Technical Enhancements

- Resolve timing issues for full Whisper + custom NLU integration
- Expand paraphrase handling for exclusion expressions
- Implement more sophisticated clarification strategies for ambiguous inputs
- Add confidence thresholding for slot extraction

### User Experience

- Provide explicit confirmations for complex constraint combinations
- Enhanced feedback when result sets become very small or empty
- Richer recipe metadata (nutrition information, difficulty level)
- Personalized recommendations based on conversation history

### Feature Additions

- Support for time-based constraints (quick recipes, meal prep)
- Cooking equipment filtering
- Collaborative filtering based on user preferences
- Recipe rating and feedback collection

---

## 🎓 Project Context

This project was developed as part of a conversational agents course, demonstrating the application of task-oriented dialogue systems in a practical domain. The system showcases the integration of modern NLU techniques (BERT), structured dialogue management (MARBEL), and knowledge representation (Prolog) in a cohesive conversational interface.

---

## 📝 License 

This project is distributed for **educational and research purposes**.

All rights reserved by the authors. See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

Special thanks to the course instructors and peer reviewers who participated in the pilot user study and provided valuable feedback.

---

## 📧 Contact

For questions or collaboration opportunities, please contact any team member via the email addresses listed above.
