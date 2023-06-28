Author: Abdelkader Alkadour

Date: 28.06.2023

This documentation provides instructions for setting up and configuring the Google Cloud Scheduler to automatically run and stop the VMs. Please follow the steps below to ensure a successful setup.

# Prerequisites
Before you begin, make sure you have the following:
- The VMs are already created 
- All VMs are in one region

# Configuration Steps
1. Open the Google Cloud Console and go to VM Instances.

    Click on INSTANCE SCHEDULES
    <img width="1100" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/9de362fb-2284-4f2d-82f7-829f48560431">
    
    Then click on CREATE SCHEDULE

    <img width="931" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/28d0bd3f-a2c0-4a90-80e5-43c711490f73">

1. Create the Scheduler.

    In the dialogue window, click on Use CRON expression, fill the name of the scheduler, set the region to the region where the VMs are created, use the following CRON expression for Start CRON expression 
    ```shell
    0 9 * * MON-FRI
    ```
    and the CRON expression for Stop CRON expression 
    ```shell
    0 17 * * MON-FRI
    ```
    Those expression ensure that the VMs are starting each work day from Monday till Friday from 09:00 to 17:00. For more expression, you can use this site: https://crontab.guru/ for creating new expressions.
    lastly pick the time zone of your country and finally hit Submit. 
    <img width="566" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/889b4c76-e6ed-4ecd-ad8f-a1cfd4603bf3">

2. add VMs to the scheduler

    After the scheduler is created, you can add VMs throw clicking on name of the Scheduler and then ADD INSTANCES TO THE SCHEDULER:
    <img width="1075" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/b11192f0-e04e-4e57-95eb-3e6e95dfe8bc">

    you may see following error message. it is normal, you will fix it in the next steps.

    <img width="588" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/ccd86bb9-ce52-490f-8ada-8316004b91c4">

    Note the service account, you will need it in following steps

2. Creating Role

    Write Roles in the search bar and go to Role in IAM & Admin and then click on CREATE ROLE:
    <img width="1114" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/45226c6a-0990-4bd3-9ed0-c5eabb3f104d">

    Choose a title for the role and the click on ADD PERMISSIONS: 
    <img width="749" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/6f9c4b42-c65f-49d5-a275-debdcf1fa7cf">

    From the dialogue box, you need two permissions. You can search for them by writing 
    ```shell
    compute.instances.start
    ```
    and 
    ```shell
    compute.instances.stop
    ```
    in the search bar:  
    <img width="565" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/32a5a046-a949-4364-996a-0a28ffeb1e4e">

    Make sure that you add them, as in the picture:  
    <img width="548" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/4316f6f6-c6cb-46c8-b568-fd1d834e41cf">

    When you are done with the permissions click on ADD and then CREATE on the create role dialogue box.

------
<img width="1214" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/ec198ff7-a3a3-4147-aac0-9be871b55d5d">
<img width="810" alt="image" src="https://github.com/amosproj/amos2023ss03-qachat/assets/33463794/55704ba6-babf-45b3-8438-70a7c4eaa556">

