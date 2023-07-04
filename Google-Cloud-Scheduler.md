
Author: Abdelkader Alkadour

Date: 28.06.2023

# Setting up and Configuring Google Cloud Scheduler for Automatic VM Management

This documentation provides instructions for setting up and configuring the Google Cloud Scheduler to automatically run and stop the VMs. Please follow the steps below to ensure a successful setup.

## Prerequisites

Before you begin, please ensure that you have the following:

- VMs: Make sure the VMs you want to automate are already created in your Google Cloud Platform (GCP) project.
- VM Region: Ensure that all the VMs are located in the same region.

## Configuration Steps

1. Open the Google Cloud Console and go to VM Instances.

    - Click on **INSTANCE SCHEDULES**.
    
    <img width="1100" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/9de362fb-2284-4f2d-82f7-829f48560431">
    
    - Then click on **CREATE SCHEDULE**.
    
    <img width="931" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/28d0bd3f-a2c0-4a90-80e5-43c711490f73">

------
2. Create the Scheduler.

    - In the dialogue window, click on **Use CRON expression**.    
    - Fill in the following details:
        - Name: Provide a name for the scheduler.
        - Region: Set the region to the region where the VMs are created.
        - Start CRON expression: Use the following CRON expression for starting the VMs each workday from Monday to Friday, from 09:00 to 17:00:
            ```
            0 9 * * MON-FRI
            ```
        - Stop CRON expression: Use the following CRON expression for stopping the VMs each workday from Monday to Friday, from 17:00 to 09:00 of the next day:
            ```
            0 17 * * MON-FRI
            ```
            You can use the [Crontab Guru](https://crontab.guru/) website for creating custom CRON expressions.
        - Time zone: Pick the time zone of your country.
        
    <img width="566" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/889b4c76-e6ed-4ecd-ad8f-a1cfd4603bf3">
    
    - Finally, click on **Submit** to create the scheduler.
------
3. Add VMs to the scheduler

    - After the scheduler is created, click on the name of the Scheduler, and then click on **ADD INSTANCES TO THE SCHEDULER**.
    
    <img width="1075" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/b11192f0-e04e-4e57-95eb-3e6e95dfe8bc">
    
    - You may see the following error message, which is normal. You will fix it in the next steps.
    
    <img width="588" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/ccd86bb9-ce52-490f-8ada-8316004b91c4">
    
    - Note the service account mentioned. You will need it in the following steps.
------
4. Creating Role

    - Write **Roles** in the search bar and go to **Role** in IAM & Admin, then click on **CREATE ROLE**.
    
    <img width="1114" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/45226c6a-0990-4bd3-9ed0-c5eabb3f104d">
    
    - Choose a title for the role and click on **ADD PERMISSIONS**.
    
    <img width="749" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/6f9c4b42-c65f-49d5-a275-debdcf1fa7cf">
    
   ```shell
    compute.instances.start
    ```
    and 
    ```shell
    compute.instances.stop
    ```
    in the search bar:  
    <img width="565" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/32a5a046-a949-4364-996a-0a28ffeb1e4e">

            
    - Make sure to add both permissions as shown in the picture.
    
    <img width="548" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/4316f6f6-c6cb-46c8-b568-fd1d834e41cf">
    
    - Once you have added the permissions, click on **ADD**, and then click on **CREATE** in the create role dialogue box.

------
5. Assign the Role to the scheduler.

    - Navigate to **IAM & Admin**. Then click on **GRANT ACCESS**.
    
    <img width="1214" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/ec198ff7-a3a3-4147-aac0-9be871b55d5d">
    
    - On the "New principle" section, choose the name of the service account you noted at the end of Step 3.
    
    - On "Assign Role," choose **Custom** and enter the name of the role you created at the end of Step 4.
    
    <img width="810" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/55704ba6-babf-45b3-8438-70a7c4eaa556">
    
    - Now you can successfully add VMs to the Scheduler, resolving the issue that was encountered in Step 3.