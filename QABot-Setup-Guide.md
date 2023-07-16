Author: Hafidz Arifin  
Author: Jesse Palarus  
Date: 17.05.23

This is a simple guide to setting up and running the QABot. The QABot is a Python application that uses the instructor-xl for embedding from HuggingFace and the wizard-lm LLM model to answer user questions based on the context retrieved from a Supabase database.

# Prerequisites

* Required python packages (in QAChat\QA_bot\tokens.env)
* A google cloud service file (Please look at [Google Cloud Database Setup](https://github.com/amosproj/amos2023ss03-qachat/wiki/Google-Cloud-DB-Setup))
* A cloud bucket called qabot_db_data (Please look at [Google Cloud Database Setup](https://github.com/amosproj/amos2023ss03-qachat/wiki/Google-Cloud-DB-Setup))

# Configuration

1. Create file with the name 'tokens.env' in QAChat directory.
2. Paste the following in the newly created file (you can also find it in our secure channel sync.com):
    ````
    DEEPL_TOKEN=<your-deepl-token>
    HF_DATASETS_DOWNLOADED_DATASETS_PATH=<path-where-the-model-should-be-saved>
    GOOGLE_APPLICATION_CREDENTIALS=<path-to-credentials_file.json>
    BACKUP_GCS_BUCKET=qabot_db_data
    ENABLE_MODULES=backup-gcs
    ````

# First Run

During the first run of the QABot, it will download the required models and embeddings, which might take some time. This
is a one-time operation, and for subsequent runs, the QABot will use the previously downloaded models and embeddings.

# Running the QABot Test

To run the QABot test, navigate to the directory QA_Bot and run the following command:

```` bash
python qa_bot.py
````

# Running the QABot server
This will run the server and open it on port 80

```` bash
python setup_server.py
````

# Performance

To run the LLM on  the GPU please firstly install the Nvidia CUDA Toolkit (requires a Nvidia GPU).
Then you can install the required packages for GPU support by running the following command:

```` bash
CMAKE_ARGS="-DLLAMA_CUBLAS=on" FORCE_CMAKE=1 pip install llama-cpp-python
````