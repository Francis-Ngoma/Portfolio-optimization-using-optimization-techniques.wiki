# Contributing to Portfolio Optimization

Thank you for considering contributing to our Portfolio Optimization project!  
We welcome improvements, bug fixes, feature suggestions, and documentation updates.  
Please follow the guidelines below to ensure smooth collaboration.

---

## 1. How to Contribute

### Fork & Clone the Repository
1. Fork the repository on GitLab.
2. Clone it locally:
git clone git@gitlab.com:project-portfolio-optimazation/portfolio-optimization-using-optimization-techniques.git
cd portfolio-optimization-using-optimization-techniques

3. Create a new branch for your changes: git checkout -b feature-branch-name

### Set Up the Environment
1. Ensure you have Python installed (>=3.8).
2. Set up the virtual environment: python -m venv venv
3. Activate the virtual environment: source venv/bin/activate  # Mac/Linux
venv\Scripts\activate  # Windows (PowerShell)
4. Install dependencies: pip install -r requirements.txt

## 2. Coding Guidlines
### Code Formatting 
- Follow PEP 8 style guidelines.
- Use docstrings for functions and modules.
- Run 'black' for auto-formatting: pip install black
black .

### Branch Naming Convention 
Use meaningful names, such as: 
feature-add-simulation
fix-bug-widget-display

### Commit Messages
Follow this format: 
[TYPE] Short description

Detailed explanation of the change.

**Example:**
[Feature] Added real-time portfolio rebalancing

Implemented rebalancing toggle with adjustable frequency to allow users to rebalance their portfolios dynamically.

**Commit Types:**
- [Feature] - New functionality
- [Fix] - Bug fixes
- [Docs] - Documentation updates
- [Refactor] - Code improvements without changing functionality


## 3. Running Tests
Before pushing changes, ensure tests pass:
pytest tests/

If adding a new function, write tests in tests/.


## 4. Submitting a Merge Request (MR)
1. Push your branch to GitLab: git push origin feature-branch-name
2. Create a Merge Request (MR) from GitLab.
3. Provide a clear title and description.
4. Request a review from maintainers.


## 5. Reporting Issues
Before opening an issue, check if it's already reported. Use the Issues section on GitLab.

Format your bug report like this:

**Description:**
- Describe the bug and its expected behavior.

**Steps to Reproduce:**
1. Open the notebook
2. Click on "Simulate"
3. Observe the error

**Expected Result:**
- The simulation should plot correctly.

**Actual Result:**
- The S&P 500 line is not appearing.

**Screenshots:**
- Attach relevant screenshots.


## 6. Community & Contact 
- Join our GitLab Discussions for feature suggestions.
- Contact maintainers via GitLab Issues.