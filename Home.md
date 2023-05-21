# QAChat in Cooperation with QAWARE (AMOS SS 2023)


<p align="center">
  <img src="https://github.com/amosproj/amos2023ss03-qachat/blob/main/QAChat/assets/QAware.png" alt="" width="250"/>
</p>

## Quicklinks
- [About](#About)
- [Vision](#Vision)
- [Setup](#Setup)
- [Documentation](#Documentation)
- [Development-Rules](#Development-Rules)
- [LLM-Research](/Documentation/LLM-Research/LLM-Research.md)
- [Slackbot](/QAChat/SlackBot/README.md)
- [[Coding Guide]]

## About
*QAChat* evaluates newly developed LLMs to create a chatbot that provides users with accurate, reliable and context-specific answers to their questions - with a focus on accessibility and ease of use. The best suited network is trained on provided data that is collected from existing communication and documentation sources. The model is made available to users through a Slackbot integration, where questions can be asked and answers are provided.

## Vision
*QAchat* envisions an environment in which access to knowledge is just a message away. We aim to leverage the rapid advancement in language model technologies to create a seamless interface that enables employees to get their questions answered accurately, quickly, efficiently, and with ease - by a general language model that is trained on specific knowledge. Our goal is to provide a simple and convenient point of contact, with an easy-to-use interface that is integrated into widely used communication tools, and to make knowledge accessible to everyone - irrespective of their geographical location, language or technical ability.


## Setup
1. First Step

## Documentation
- For the Team Google Sheet go to: [Google Sheet](https://docs.google.com/spreadsheets/d/1YPjbiAhNvHcSZrW76hD67fqGCg3-shARfk5d4C8jOtA)

- For other Documentation go to: [Documentation Folder](/Documentation/README.md)

## Development-Rules

*Branch Rules & Integration*

1. When developing a new Feature / Working on an Issue with fragments that get uploaded, create a new brnach from the main branch with follwing naming shema: **category/IssueNumber_Feature_name**

- category is one of the following: fix / feature / refactoring / doc 
- IssueNumber: The number the issue has in the github project board, to better track branches to issues
-  Feature_name: the last part of the branch name is the feature name. This should give a short understandable summary of the feature/issue

2. Before integrating the code into the main-branch, a Pull-Request must be created, that at least one other developer reviews with a an "Approve"-Review and no outstanding requested changes.

3. Furthermore a branch is only then merged into main, when it is tested and will not break the project.

4. If checks are implemented, check if they run sucessfully

## LLM-Research
We have researched the following concepts:
- [Index Search](https://github.com/amosproj/amos2023ss03-qachat/wiki/Index-Search)
- [Semantic Search](https://github.com/amosproj/amos2023ss03-qachat/wiki/Semantic-Search)
- [Finetune](https://github.com/amosproj/amos2023ss03-qachat/wiki/Finetune)

And decided that Semantic Search would be best applied to our application.

Moreover we researched about diffrent ways to host the LLM
- [LLM Server Hosting](https://github.com/amosproj/amos2023ss03-qachat/wiki/LLM-Server-Hosting)

And decided that Cloud Hosting would be the best way for us.

## Slackbot
- [Slackbot Deployment](https://github.com/amosproj/amos2023ss03-qachat/wiki/Slackbot-Deployment)
- [Slackbot Requierements](https://github.com/amosproj/amos2023ss03-qachat/wiki/Slack-Bot-Requierements)

## Pages die noch ihr Zuhause suchen 
- [Technology Stack](https://github.com/amosproj/amos2023ss03-qachat/wiki/Technology-Stack)
- [Textual Explanations](https://github.com/amosproj/amos2023ss03-qachat/wiki/Textual-Explanations)
- [Communication Protocols](https://github.com/amosproj/amos2023ss03-qachat/wiki/Communication-Protocols)

