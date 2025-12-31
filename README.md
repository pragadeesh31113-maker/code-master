# Code Master

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Installation & Setup](#installation--setup)
5. [Running the Application](#running-the-application)
6. [Project Structure](#project-structure)
7. [API Documentation](#api-documentation)
8. [Frontend Components](#frontend-components)
9. [Backend Architecture](#backend-architecture)
10. [Configuration](#configuration)
11. [Development Guide](#development-guide)
12. [Troubleshooting](#troubleshooting)

---

## Project Overview

**Code Sensei** is an AI-powered code analysis and learning platform that provides intelligent code reviews, performance analysis, and interactive guidance for software developers. The platform uses advanced parsing and AI to analyze code across multiple programming languages and offer actionable insights.

### Key Features
- 🤖 **AI-Powered Analysis**: Uses Google Gemini API for intelligent code review
- 📊 **Multi-Language Support**: Python, JavaScript, C++, Java, C#
- 🔍 **Advanced Code Parsing**: Tree-sitter based parsing for accurate syntax understanding
- 💬 **Interactive Chat**: Real-time conversation about code with the AI
- ⚡ **Performance Analysis**: Identifies Big O complexity and optimization opportunities
- 🐛 **Linting Integration**: Detects syntax errors and code quality issues
- 📈 **Graph-Based Architecture**: LangGraph for intelligent workflow routing

---

## Architecture

### High-Level Design

```
┌─────────────────────────────────────────────────────────────┐
│                    React Frontend (Vite)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Editor     │  │   Analysis   │  │     Chat     │      │
│  │   Panel      │  │    Panel     │  │  Component   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└────────────────────────┬────────────────────────────────────┘
                         │ Axios HTTP
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   FastAPI Backend                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         API Endpoints (/analyze, /chat)             │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │   Parser Engine (Tree-Sitter)                        │   │
│  │   - Function Extraction                              │   │
│  │   - Syntax Validation                                │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │   LangGraph Agent (AI Orchestration)                 │   │
│  │   - Language Router                                  │   │
│  │   - Linter Engine                                    │   │
│  │   - Language-Specific Experts                        │   │
│  │   - Guardrail Node                                   │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │   Expert Nodes (Language-Specific)                   │   │
│  │   - Python Expert                                    │   │
│  │   - JavaScript Expert                                │   │
│  │   - C++ Expert                                        │   │
│  │   - Java Expert                                       │   │
│  │   - C# Expert                                         │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │   Google Gemini API Integration                      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

1. **Code Input**: User submits code via the React frontend
2. **Parsing**: Tree-Sitter parser extracts functions and validates syntax
3. **Routing**: AI agent routes to appropriate language expert based on code type
4. **Analysis**: Gemini API analyzes code with language-specific prompts
5. **Response**: Results are returned with complexity analysis and recommendations
6. **Chat**: User can ask follow-up questions in interactive chat

---

## Tech Stack

### Frontend
- **React 19**: UI framework with latest React features
- **Vite**: Fast build tool and dev server
- **Monaco Editor**: Code editor integration via `@monaco-editor/react`
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Framer Motion**: Smooth animations and transitions
- **Lucide React**: Icon library
- **Axios**: HTTP client for API calls
- **React Markdown**: Markdown rendering for formatted responses

### Backend
- **FastAPI**: High-performance Python web framework
- **Tree-Sitter**: Parser library for accurate code syntax analysis
- **LangChain**: Framework for building AI chains and agents
- **LangGraph**: Graph-based orchestration for AI workflows
- **Google Generative AI**: Gemini API for AI-powered code analysis
- **SQLite**: Database for storing analysis history and training data
- **Pydantic**: Data validation and settings management
- **Flake8**: Python linting

### Languages Supported
- Python
- JavaScript
- C++
- Java
- C#

---

## Installation & Setup

### Prerequisites
- Python 3.10+
- Node.js 18+
- npm or yarn
- Google API Key (for Gemini API)

### Step 1: Clone & Navigate

```bash
cd code-sensei-server-master
cd code-sensei-client-master
```

### Step 2: Backend Setup

```bash
# Navigate to server directory
cd code-sensei-server-master

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Step 3: Configure Environment

Create a `.env` file in the `code-sensei-server-master` directory:

```env
GOOGLE_API_KEY=your_google_gemini_api_key_here
```

**How to get Google API Key:**
1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Click "Get API Key"
3. Create a new API key
4. Copy and paste it into `.env`

### Step 4: Frontend Setup

```bash
# Navigate to client directory
cd code-sensei-client-master

# Install dependencies
npm install

# Create .env file if needed for API configuration
# API is configured in src/services/api.js
```

---

## Running the Application

### Terminal 1: Start Backend Server

```bash
cd code-sensei-server-master

# Activate virtual environment (if not already)
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Run FastAPI server
python -m uvicorn backend:app --reload --host 0.0.0.0 --port 8000
```

Server will start at `http://localhost:8000`

### Terminal 2: Start Frontend Development Server

```bash
cd code-sensei-client-master

# Run Vite dev server
npm run dev
```

Frontend will start at `http://localhost:5173`

### Access the Application

Open your browser and navigate to: `http://localhost:5173`

---

## Project Structure

### Frontend Structure

```
code-sensei-client-master/
├── src/
│   ├── components/
│   │   ├── ChatComponent.jsx       # Interactive chat interface
│   │   ├── EditorPanel.jsx         # Code editor panel
│   │   └── SenseiPanel.jsx         # Analysis results display
│   ├── services/
│   │   └── api.js                  # API client (Axios)
│   ├── App.jsx                     # Main app component
│   ├── main.jsx                    # Entry point
│   └── index.css                   # Global styles
├── index.html                      # HTML template
├── package.json                    # Dependencies
├── vite.config.js                  # Vite configuration
└── eslint.config.js                # ESLint rules
```

### Backend Structure

```
code-sensei-server-master/
├── backend.py                      # FastAPI application & routes
├── ai_agent.py                     # LangGraph agent orchestration
├── chat_agent.py                   # Chat conversation handler
├── parser_engine.py                # Tree-Sitter code parsing
├── linter_engine.py                # Static analysis (flake8)
├── database.py                     # SQLite database operations
├── schemas.py                      # Pydantic data models
├── shared_state.py                 # LangGraph agent state
├── requirements.txt                # Python dependencies
├── training_data.db                # SQLite database
└── experts/
    ├── base_expert.py              # Base expert class
    ├── python_expert.py            # Python language expert
    ├── js_expert.py                # JavaScript language expert
    ├── cpp_expert.py               # C++ language expert
    ├── java_expert.py              # Java language expert
    ├── csharp_expert.py            # C# language expert
    └── generic_expert.py           # Generic language fallback
```

---

## API Documentation

### Base URL
`http://localhost:8000`

### Endpoints

#### 1. **POST /analyze**

Analyzes code and returns detailed insights.

**Request Body:**
```json
{
  "code": "def find_duplicate(nums):\n    for i in range(len(nums)):\n        for j in range(i + 1, len(nums)):\n            if nums[i] == nums[j]:\n                return nums[i]\n    return -1",
  "language": "python"
}
```

**Query Parameters:**
- `language` (string): Programming language - `python`, `javascript`, `cpp`, `java`, `csharp`

**Response:**
```json
{
  "results": [
    {
      "meta": {
        "function_name": "find_duplicate",
        "start_line": 1,
        "end_line": 6,
        "code": "..."
      },
      "analysis": {
        "summary": "...",
        "complexity_analysis": {
          "time_complexity": "O(n²)",
          "space_complexity": "O(1)",
          "verdict": "POOR"
        },
        "issues": [
          {
            "severity": "high",
            "title": "Inefficient nested loop",
            "description": "...",
            "fix": "..."
          }
        ],
        "learning_points": [
          {
            "concept": "Time Complexity",
            "explanation": "..."
          }
        ]
      }
    }
  ]
}
```

**Status Codes:**
- `200`: Success
- `400`: Bad request (empty code, invalid input)
- `500`: Server error, parser error, or language mismatch

---

#### 2. **POST /chat**

Sends a message in the chat and receives AI response.

**Request Body:**
```json
{
  "message": "How can I optimize this to O(n)?",
  "code": "...",
  "language": "python",
  "chat_history": [
    {
      "role": "user",
      "content": "Can you analyze this code?"
    },
    {
      "role": "assistant",
      "content": "This code has O(n²) time complexity..."
    }
  ]
}
```

**Response:**
```json
{
  "response": "You can optimize this using a HashSet..."
}
```

**Status Codes:**
- `200`: Success
- `400`: Bad request
- `500`: Server error

---

### Error Handling

The API returns error responses in the following format:

```json
{
  "detail": "Error message describing what went wrong"
}
```

Common errors:
- **"Code cannot be empty"**: User submitted empty code
- **"Language mismatch detected"**: Code syntax doesn't match selected language
- **"GOOGLE_API_KEY not found"**: API key not configured in `.env`
- **"Parser Error: [details]"**: Tree-Sitter parsing failed

---

## Frontend Components

### EditorPanel.jsx
- Code editor with syntax highlighting
- Language selector dropdown
- Submit button to trigger analysis
- Real-time code editing

**Props:**
- `code` (string): Current code content
- `setCode` (function): Update code state
- `language` (string): Selected programming language
- `setLanguage` (function): Update language selection
- `onAnalyze` (function): Callback when analyze button is clicked
- `loading` (boolean): Shows loading spinner during analysis

### SenseiPanel.jsx
- Displays analysis results
- Shows complexity analysis (Time/Space)
- Lists identified issues with severity levels
- Provides learning points and fixes
- Highlights functions with color-coded status

**Props:**
- `analysis` (object): Analysis results from API
- `language` (string): Code language
- `activeBlock` (string): Currently focused code block
- `onBlockClick` (function): Handle block selection

### ChatComponent.jsx
- Interactive chat interface
- Message history display
- User and assistant message distinction
- Markdown rendering for formatted responses
- Real-time message streaming

**Props:**
- `codeContext` (string): Current code being analyzed
- `language` (string): Code language
- `messages` (array): Chat message history
- `setMessages` (function): Update messages

---

## Backend Architecture

### Parsing Engine (parser_engine.py)

The `TreeSitterParser` class handles code parsing:

```python
class TreeSitterParser:
    def extract_functions(code: str, lang_name: str) -> List[Dict]
        # Extracts function definitions from code
        # Returns: List of functions with metadata
    
    def _check_syntax_validity(node, lang_name)
        # Validates code syntax
        # Raises ValueError if syntax errors detected
    
    def _build_global_symbol_table(node, code) -> Dict
        # Builds symbol table of classes, structs, globals
```

**Supported Languages:**
- Python: `function_definition`
- JavaScript: `function_declaration`, `arrow_function`, `method_definition`
- C++: `function_definition`
- Java: `method_declaration`, `constructor_declaration`
- C#: `method_declaration`, `local_function_statement`

---

### AI Agent (ai_agent.py)

The `LangGraph` agent orchestrates code analysis:

```
Graph Structure:
START → guardrail_node → linter_node → route_language → 
         [python_expert | js_expert | cpp_expert | java_expert | csharp_expert | generic_expert] 
         → END
```

**Nodes:**
1. **guardrail_node**: Pre-analysis validation (code length, format)
2. **linter_node**: Static analysis using flake8 (Python)
3. **route_language**: Routes to language-specific expert
4. **Expert Nodes**: Language-specific analysis with Gemini API

---

### Language Experts (experts/)

Each expert implements language-specific analysis:

```python
def analyze_with_persona(
    state: AgentState,
    lang_label: str,
    specific_instructions: str
) -> Dict
    # Calls Gemini API with language-specific prompt
    # Returns structured CodeSenseiAnalysis output
```

**Expert Responsibilities:**
- Language-specific idioms and best practices
- Performance optimization suggestions
- Common pitfalls and anti-patterns
- Learning recommendations

---

### Chat Agent (chat_agent.py)

Handles conversational interactions about code:

```python
class CodeSenseiChat:
    def chat(code: str, language: str, messages: List) -> str
        # Processes follow-up questions about code
        # Maintains conversation context
        # Returns formatted response
```

---

### Database (database.py)

SQLite database for storing:
- Analysis history
- User feedback
- Training data
- Code snippets

```python
def create_table()
    # Creates tables on startup

def get_db() -> Connection
    # Dependency injection for DB connection
```

---

### Schemas (schemas.py)

Pydantic models for request/response validation:

```python
class CodeRequest(BaseModel):
    code: str
    language: str

class ChatRequest(BaseModel):
    message: str
    code: str
    language: str
    chat_history: List[Dict]

class FeedbackRequest(BaseModel):
    analysis_id: str
    feedback: str

class CodeSenseiAnalysis(BaseModel):
    summary: str
    complexity_analysis: ComplexityAnalysis
    issues: List[Issue]
    learning_points: List[LearningPoint]
```

---

## Configuration

### Environment Variables

Create `.env` file in `code-sensei-server-master`:

```env
# Required: Google Gemini API Key
GOOGLE_API_KEY=your_key_here

# Optional: Database settings
DATABASE_URL=sqlite:///training_data.db

# Optional: API settings
API_PORT=8000
API_HOST=0.0.0.0
```

### Frontend API Configuration

In `src/services/api.js`:

```javascript
const API_BASE_URL = "http://localhost:8000";
```

Modify this if running backend on different host/port.

### CORS Configuration

Backend CORS settings in `backend.py`:

```python
origins = [
    "http://localhost:5173",  # Frontend dev server
    "http://localhost:3000",  # Alternative frontend port
]
```

Add your frontend URL here for production.

---

## Development Guide

### Adding a New Language Support

1. **Install Tree-Sitter Grammar:**
   ```bash
   pip install tree-sitter-<language>
   ```

2. **Update parser_engine.py:**
   ```python
   STRATEGIES = {
       "newlang": LanguageStrategy(
           tree_sitter_newlang,
           ["function_node_type_1", "function_node_type_2"]
       ),
       # ... existing
   }
   ```

3. **Create Language Expert:**
   Create `experts/newlang_expert.py`:
   ```python
   from base_expert import analyze_with_persona
   
   def newlang_expert_node(state):
       return analyze_with_persona(
           state,
           lang_label="NewLang",
           specific_instructions="..."
       )
   ```

4. **Register in AI Agent:**
   ```python
   # In ai_agent.py
   graph.add_node("newlang_expert", newlang_expert_node)
   # Add routing logic
   ```

5. **Frontend Support:**
   Update `EditorPanel.jsx` language dropdown

---

### Running Tests

```bash
# Python tests (if available)
pytest

# Frontend tests (if available)
npm test

# Linting
cd code-sensei-client-master
npm run lint

cd ../code-sensei-server-master
flake8 .
```

---

### Building for Production

**Frontend:**
```bash
cd code-sensei-client-master
npm run build
# Outputs to dist/
```

**Backend:**
```bash
cd code-sensei-server-master
# Deploy with uvicorn, gunicorn, or Docker
uvicorn backend:app --host 0.0.0.0 --port 8000
```

---

## Troubleshooting

### Frontend Can't Connect to Backend

**Error:** "Failed to connect to backend. Is FastAPI running?"

**Solutions:**
1. Ensure backend is running on `http://localhost:8000`
2. Check CORS configuration in `backend.py`
3. Verify firewall isn't blocking port 8000
4. Check browser console for detailed error

### Missing Google API Key

**Error:** "GOOGLE_API_KEY not found"

**Solutions:**
1. Create `.env` file in `code-sensei-server-master`
2. Add `GOOGLE_API_KEY=your_key` to `.env`
3. Restart backend server
4. Get API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

### Language Mismatch Detected

**Error:** "Language mismatch detected"

**Causes & Solutions:**
- Selected language doesn't match code syntax
- Tree-Sitter parser can't parse the code
- **Fix:** Ensure code is valid syntax for selected language

### Parser Errors

**Error:** "Parser Error: [details]"

**Solutions:**
1. Check code syntax validity
2. Ensure language selection is correct
3. Try with a simpler code snippet
4. Check Tree-Sitter version compatibility

### Dependencies Issues

**Python dependencies won't install:**
```bash
# Upgrade pip
python -m pip install --upgrade pip

# Install with constraints
pip install -r requirements.txt --use-deprecated=legacy-resolver
```

**Node dependencies issues:**
```bash
# Clear cache
npm cache clean --force

# Reinstall
rm -rf node_modules package-lock.json
npm install
```

### Port Already in Use

**Backend port 8000 in use:**
```bash
# Find and kill process on port 8000 (Windows PowerShell)
Get-Process -Id (Get-NetTCPConnection -LocalPort 8000).OwningProcess | Stop-Process

# Or use different port
uvicorn backend:app --port 8001
```

**Frontend port 5173 in use:**
```bash
npm run dev -- --port 5174
```

---

## Performance Optimization Tips

1. **Code Analysis:**
   - Break large files into smaller functions
   - Analysis runs faster on smaller code segments

2. **Chat Performance:**
   - Keep chat history manageable (limit old messages)
   - Clear chat for new analysis sessions

3. **API Calls:**
   - Implement request debouncing for rapid changes
   - Cache analysis results when possible

4. **Frontend:**
   - Use React.memo for expensive components
   - Lazy load chat and analysis panels

---

## Contributing

To contribute to Code Sensei:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/YourFeature`
3. Make your changes
4. Write/update tests
5. Commit: `git commit -m 'Add YourFeature'`
6. Push: `git push origin feature/YourFeature`
7. Open a Pull Request

---

## License

[Specify your license here - e.g., MIT, Apache 2.0, etc.]

---

## Support & Contact

For issues, questions, or suggestions:
- Create an issue in the repository
- Contact the development team
- Check existing documentation

---

## Roadmap

Future enhancements planned:
- [ ] More language support (Go, Rust, etc.)
- [ ] Code quality metrics dashboard
- [ ] Collaborative code review features
- [ ] Custom linting rules
- [ ] Code snippet library
- [ ] Performance benchmarking
- [ ] Integration with GitHub/GitLab
- [ ] IDE extensions (VS Code, PyCharm)

---

**Last Updated:** December 31, 2025

For the latest information, visit the repository.

