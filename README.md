# n8n YouTube Shorts Automation Workflow

## Overview
This document provides detailed instructions for setting up the n8n YouTube Shorts automation workflow, including setup instructions for Ollama, configuration of the YouTube API, and usage guidelines.

## Ollama Setup
1. ### Installation
   - Download the Ollama CLI from the [official website](https://ollama.com/download).
   - Follow the installation instructions for your operating system.

2. ### Configuration
   - Open a terminal and run the command to set up Ollama:  
     ```
     ollama setup
     ```
   - Follow the prompts to complete the setup process.

## YouTube API Configuration
1. ### Create a Project in Google Cloud
   - Go to the [Google Cloud Console](https://console.cloud.google.com/).
   - Create a new project and give it a name.

2. ### Enable YouTube Data API
   - In the left sidebar, navigate to **APIs & Services > Library**.
   - Search for **YouTube Data API v3** and enable it for your project.

3. ### Create Credentials
   - Navigate to **APIs & Services > Credentials**.
   - Click on **Create Credentials** and select **API key**.
   - Store your API key securely.

## Usage Instructions
1. ### Running the Workflow
   - Open the n8n application.
   - Import the YouTube Shorts automation workflow.
   - Configure the nodes with the required parameters, including the API key.
   - Execute the workflow to automate your YouTube Shorts posting process.

2. ### Troubleshooting
   - If you encounter issues, check the logs within n8n for error messages.
   - Ensure that your API key is valid and that YouTube Data API is enabled in the Google Cloud Console.

## Conclusion
By following these instructions, you can successfully set up the n8n YouTube Shorts automation workflow and optimize your content posting on YouTube.