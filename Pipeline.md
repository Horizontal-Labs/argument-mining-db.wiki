# Argument Mining Pipeline

This project implements an argument mining pipeline designed to analyze and classify dialogues. The system comprises the following key components:

![image](https://github.com/user-attachments/assets/a0fc411e-4ae4-4cad-a958-821836d2d8f6)

1.  **Client:**
    * Represents a user interacting with our Argument Mining Pipeline.
    * Visits the web application (accessible at `Argument-mining.ddns.Net`).
    * Views previously classified dialogues.
    * Uploads new dialogues for classification by the pipeline.

2.  **Web Application (Container - NGINX/Apache):**
    * Serves as the entry point for the Client.
    * Delivers the static HTML, CSS, and JavaScript that constitute the Simple Page Application to the Client's web browser.

3.  **Simple Page Application (Container - Probably TypeScript or Python):**
    * Runs in the Client's web browser.
    * Handles user interactions and presents a graphical user interface.
    * Takes a dialogue as input from the user.
    * Makes API calls (in JSON format) to the API Application to initiate the classification process.
    * Receives the classified dialogue (potentially including stance information) and a diagram representing the argumentative structure from the API Application.
    * Renders the classified dialogue and the diagram for the Client to view.

4.  **API Application (Container - FastAPI Python Application):**
    * Acts as the backend logic for the argument mining process.
    * Provides an API endpoint to accept dialogue text (likely in JSON format) from the Simple Page Application.
    * Houses the chosen argument mining model.
    * Processes the input dialogue using the model to identify and classify argumentative components (e.g., claims, premises).
    * Potentially determines the stance of arguments.
    * Generates a structured representation of the classified dialogue and potentially a diagram of the argument structure.
    * Returns the classified dialogue and diagram data (in JSON format) back to the Simple Page Application.

In essence, the pipeline follows this flow: A user interacts with a web interface to upload a dialogue. This interface sends the dialogue to a backend API, which processes it using a machine learning model for argument mining. The results, including the classification and a visual representation, are then sent back to the user's web browser for display.

