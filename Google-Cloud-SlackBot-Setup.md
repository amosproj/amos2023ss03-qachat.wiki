Author: Jesse Palarus  
Author: Amela Pucic 

Date: 20.06.23

This documentation provides instructions for setting up and configuring the Google Cloud environment to run the SlackBot using the provided commands. Please follow the steps below to ensure a successful setup.

# Note
This is only necessary to configure once per Google Cloud project. For our QAChat this is already done!

# Prerequisites
Before you begin, make sure you have the following:

1. A Google Cloud account. If you don't have one, you can sign up at  
https://cloud.google.com/.

2. Google Cloud SDK installed. You can download and install it from  
https://cloud.google.com/sdk/gcloud.


# Configuration Steps
1. Open the Google Cloud Console and sign in to your Google Cloud account.

2. Initialize the project where you want to run the SlackBot. You can do this by running the following command in the terminal:

    ```shell
    gcloud init
    ```

    This command will sign you in and configure the project.

3. Connect the project to a billing account. Go to the Google Cloud Console, navigate to "Billing" under "IAM & Admin," and follow the instructions to connect a billing account to your project.

4. Enable the Compute Engine API by running the following command:
    ```shell
    gcloud services enable compute.googleapis.com
    ```


5. Replace `<ProjectID>` with the ProjectID of your project and `<Region>` with the region where you want to deploy the SlackBot. Make sure GPUs are available in your region. Run the following command to create the instance:
    ```shell
    gcloud compute instances create slack-bot \
    --zone=<Region> \
    --machine-type=e2-medium \
    --network-interface=network-tier=PREMIUM,stack-type=IPV4_ONLY,subnet=default \
    --maintenance-policy=MIGRATE \
    --provisioning-model=STANDARD \
    --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append \
    --tags=http-server,https-server \
    --create-disk=auto-delete=yes,boot=yes,device-name=slack-bot,image=projects/debian-cloud/global/images/debian-11-bullseye-v20230615,mode=rw,size=10,type=projects/<ProjectID>/zones/<Region>/diskTypes/pd-balanced \
    --no-shielded-secure-boot \
    --shielded-vtpm \
    --shielded-integrity-monitoring \
    --labels=goog-ec-src=vm_add-gcloud \
    --reservation-affinity=any
    ```


6. SSH into the instance by running the following command:
    ```shell
    gcloud compute ssh --zone <Region> "root@slack-bot"
    ```
    Replace `<Region>` with the region of your instance.

7.  Install dependencies:
    ```shell
    sudo apt update
    sudo apt upgrade -y
    sudo apt install git python3-pip -y
    
    ```


8. Clone the SlackBot repository and navigate to the appropriate directory:
    ```shell
    git clone https://github.com/amosproj/amos2023ss03-qachat.git
    cd amos2023ss03-qachat/
    export PYTHONPATH="$PYTHONPATH:$(pwd)"
    cd QA_Chat
    ```

9. Create a token environment file:
    ```shell
    nano tokens.env
    ```
    Edit the file and add the required tokens which you will find [here](https://cp.sync.com/files/3557120321). Save and exit the editor.


10. Navigate to the SlackBot directory and install the Python dependencies:
    ```shell
    cd Slack_Bot/
    pip install -r requirements.txt
    ```

11. Start the SlackBot server:
    ```shell
    python3 qa_agent.py
    ```
12. Close terminal


Congratulations! You have successfully set up and configured the Google Cloud environment for running the SlackBot.