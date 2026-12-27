# Plasmo - Malaria Detection System

## Setup Instructions
1. Ensure you have Python installed on your system.
2. Open your terminal or command prompt in this directory.
3. Install the required dependencies by running:
   pip install -r requirements.txt
4. Ensure 'malaria_model.keras', 'app.py', and 'Plasmo.html' are located in this same folder.

## Running the Application
1. Start the FastAPI backend server by running the following command:
   py -m uvicorn app:app --reload --port 8000
2. Once the server is running and says "Application startup complete", leave the terminal open.
3. Simply double-click the 'Plasmo.html' file to open the diagnostic workstation interface in your web browser.
