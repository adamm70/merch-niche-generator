# Hybrid Niche Generator for Merch on Demand

An AI-powered tool to generate unique hybrid niche ideas for an Amazon Merch on Demand t-shirt business, built with React and the Google Gemini API.

This application helps sellers break into unsaturated markets by combining user-provided creative concepts while actively avoiding common, costly mistakes. The backend is powered by a secure Netlify serverless function to protect the Google API key.

## ✨ Features

-   **AI-Powered Ideas**: Leverages the Google Gemini API to generate 10 creative and commercially viable niche ideas.
-   **Customizable Inputs**: Tailor the AI's output by providing your own creative "vibe" or methodology.
-   **Strategic Constraints**: Input common mistakes to avoid, ensuring the generated ideas are strategic and well-vetted.
-   **Responsive UI**: Clean, modern, and fully responsive interface built with Tailwind CSS.
-   **Secure by Design**: The API key is kept safe on the backend using a serverless function proxy, never exposing it to the client.
-   **Instant Feedback**: Includes loading states and clear error handling for a smooth user experience.

## 🛠️ Tech Stack

-   **Frontend**: React, TypeScript, Tailwind CSS
-   **AI**: Google Gemini API (`@google/genai`)
-   **Hosting & Backend**: Netlify
-   **Serverless Functions**: Node.js

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

-   [Node.js](https://nodejs.org/) (v18 or later recommended)
-   [Git](https://git-scm.com/)
-   A Google Gemini API Key. You can get one from [Google AI Studio](https://aistudio.google.com/app/apikey).

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/merch-niche-generator.git
    cd merch-niche-generator
    ```

2.  **Install dependencies for the serverless function:**
    The project's dependencies are required for the Netlify function to run.
    ```sh
    npm install
    ```

### Running Locally

We use the Netlify CLI to simulate the production environment, including the serverless function.

1.  **Install the Netlify CLI:**
    ```sh
    npm install -g netlify-cli
    ```

2.  **Create a local environment file:**
    Create a file named `.env` in the root of your project and add your API key:
    ```
    API_KEY=your_google_gemini_api_key_here
    ```

3.  **Run the development server:**
    This command will serve your static files and run the serverless function locally.
    ```sh
    netlify dev
    ```
    Your application will be available at `http://localhost:8888`.

## 部署 (Deployment)

This project is configured for easy deployment with [Netlify](https://www.netlify.com/).

1.  **Push to GitHub:**
    Create a new repository on GitHub and push your code.

2.  **Connect to Netlify:**
    -   Log in to your Netlify account.
    -   Click "Add new site" -> "Import an existing project".
    -   Connect to your Git provider and select your repository.

3.  **Configure Settings:**
    Netlify will automatically detect the `netlify.toml` file. The build settings should be correct by default.

4.  **Add Environment Variable:**
    This is the most important step to ensure your deployed app can securely access the API.
    -   In your Netlify site dashboard, go to `Site configuration` > `Build & deploy` > `Environment variables`.
    -   Click `Add a variable` and add the following:
        -   **Key**: `API_KEY`
        -   **Value**: `your_google_gemini_api_key_here`

5.  **Deploy:**
    Trigger a new deploy in the "Deploys" tab on Netlify. Your site will be live!
