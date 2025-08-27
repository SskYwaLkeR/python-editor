# Python Code Executor

A web-based Python code execution environment built with Flask. This application provides a simple interface to write and execute Python code in your browser with real-time output display.

## Features

- 🖥️ Web-based Python code editor
- ⚡ Real-time code execution
- 📊 Display of both stdout and stderr
- ⏱️ 15-second execution timeout for safety
- 🎨 Dark theme editor interface

## Prerequisites

- Python 3.12 or higher
- Either `uv` (recommended) or `pip` for package management

## Installation & Setup

### Option 1: Using uv (Recommended)

[uv](https://github.com/astral-sh/uv) is a fast Python package installer and resolver.

1. **Install uv** (if not already installed):
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. **Clone and navigate to the project**:
   ```bash
   git clone <your-repo-url>
   cd python-editor
   ```

3. **Install dependencies**:
   ```bash
   uv sync
   ```

4. **Run the application**:
   ```bash
   uv run python app.py
   ```

   Or alternatively:
   ```bash
   uv run app.py
   ```

### Option 2: Using Python and pip

1. **Clone and navigate to the project**:
   ```bash
   git clone <your-repo-url>
   cd python-editor
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On macOS/Linux
   # or
   venv\Scripts\activate     # On Windows
   ```

3. **Install dependencies**:
   ```bash
   pip install flask
   ```

   Or install from pyproject.toml:
   ```bash
   pip install -e .
   ```

4. **Run the application**:
   ```bash
   python3 app.py
   ```

## Usage

1. **Start the application** using either method above
2. **Open your browser** and navigate to `http://localhost:5000`
3. **Write Python code** in the editor on the left side
4. **Click "Execute"** to run your code
5. **View results** in the output panel on the right side

### Example Code to Try

```python
# Simple hello world
print("Hello, World!")

# Math operations
import math
print(f"The square root of 16 is: {math.sqrt(16)}")

# List comprehension
numbers = [1, 2, 3, 4, 5]
squares = [x**2 for x in numbers]
print(f"Squares: {squares}")
```

## Development

### Project Structure

```
python-editor/
├── app.py              # Main Flask application
├── pyproject.toml      # Project configuration and dependencies
├── uv.lock            # Lock file for uv dependencies
├── README.md          # This file
└── templates/
    └── index.html     # Web interface template
```

### Running in Development Mode

The application runs in debug mode by default, which means:
- Auto-reload on code changes
- Detailed error messages
- Debug toolbar available

### Security Considerations

⚠️ **Warning**: This application executes arbitrary Python code. It should only be used in a secure, isolated environment and never exposed to untrusted users in production.

Current safety measures:
- 15-second execution timeout
- Subprocess isolation
- No file system access from the web interface

## API Endpoints

### `GET /`
Returns the main HTML interface.

### `POST /execute`
Executes Python code and returns the result.

**Request Body:**
```json
{
  "code": "print('Hello, World!')"
}
```

**Response:**
```json
{
  "stdout": "Hello, World!\n",
  "stderr": ""
}
```

**Error Response:**
```json
{
  "error": "No code provided"
}
```

## Troubleshooting

### Common Issues

1. **Port already in use**:
   ```
   OSError: [Errno 48] Address already in use
   ```
   Solution: Kill the process using port 5000 or change the port in `app.py`

2. **Module not found errors**:
   - Ensure you've activated your virtual environment
   - Verify Flask is installed: `pip list | grep Flask` or `uv pip list | grep Flask`

3. **Permission errors**:
   - On macOS/Linux, ensure you have proper permissions
   - Try running with `sudo` if necessary (not recommended for development)

### Getting Help

If you encounter issues:
1. Check that Python 3.12+ is installed: `python3 --version`
2. Verify Flask installation: `python3 -c "import flask; print(flask.__version__)"`
3. Check the terminal output for detailed error messages

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source. Please check the LICENSE file for details.