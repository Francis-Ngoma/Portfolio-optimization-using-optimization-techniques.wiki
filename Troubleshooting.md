# Troubleshooting Guide

## 1. Virtual Environment Issues
### Problem: Virtual environment not activating  
**Solution:**
- Ensure you are in the project directory.
- Run: source venv/bin/activate # Mac/Linux venv\Scripts\activate # Windows (PowerShell)
- If you get a permission error, try running: Set-ExecutionPolicy Unrestricted -Scope Process

## 2. Package Installation Issues
### Problem: `pip install -r requirements.txt` fails  
**Solution:**
- Ensure the virtual environment is activated before running the command.
- Try updating pip: python -m pip install --upgrade pip
- If an HTTPS connection error occurs, check your internet connection or try: pip install --trusted-host pypi.org --trusted-host pypi.python.org --trusted-host=files.pythonhosted.org -r requirements.txt

## 3. Git Issues
### Problem: Changes are not updating in GitLab  
**Solution:**
- Ensure all files are staged before committing: git add . git commit -m "Updated project files" git push origin main
- If an authentication error occurs, ensure you are logged in: git config --global credential.helper store

## 4. Jupyter Notebook Issues
### Problem: Widgets not displaying correctly  
**Solution:**
- Ensure `ipywidgets` is installed: pip install ipywidgets jupyter nbextension enable --py widgetsnbextension 

### Problem: Notebook UI is not updating  
**Solution:**
- Restart the kernel and rerun all cells.

## 5. Data Fetching Issues
### Problem: Unable to retrieve stock data  
**Solution:**
- Check if Yahoo Finance is reachable by running: ping finance.yahoo.com
- Ensure `yfinance` is installed and up-to-date: pip install --upgrade yfinance
- If data is still missing, verify that stock tickers are correct.

## 6. Visualization Issues
### Problem: Portfolio comparison graphs not appearing  
**Solution:**
- Ensure `matplotlib` and `seaborn` are installed: pip install matplotlib seaborn
- Check if figures are being explicitly displayed:
```python
import matplotlib.pyplot as plt
plt.show()

