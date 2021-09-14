## Telegram Bot 

Telegram bots are third-party applications that run inside Telegram. It can do many things such as Game, Poll, Custom Actions / Workflows, Push notifications, reminders among many other utilities available. 

**The purpose of this project is to build a telegram bot that would support the workflow and coordination of **PINUS Tech teams** during the development of other projects.**

***
 
## Background 

In recent years, tech has been a booming industry. More and more freshmen are coming into CS and therefore the number of people joining PINUS Tech is also surging. However, managing a lot of people is very difficult. Many companies have internal tools that would support their workflows, for example, Sea and Shopee have been using [SeaTalk](https://seatalk.io/) for internal communication. 

Therefore, to accommodate the growing number of PINUS Tech members, we want to have **dev tools** that would smoothen our workflows. One easy tool is the Telegram bot. Telegram is very popular in Singapore. It's open-source, and you can make a bot that supports various actions including games. 

## Requirements 

The telegram bots must be able to support at least these following functionalities (in user stories form) : 

1. As a pinus tech member, I want the bot to be able to remind the group before the events started (with the set timing, e.g. remind me at 11 AM) 
2. As a pinus tech member, I want to be able to add reminders and events which contain a name, description, and the timing of the event
3. As a pinus tech member, I want to be able to add recurrent events 
***
1. As the tech director/project leader, I want to be able to add a bot into a telegram group that is linked to a specific project that would notify that group to that project (which might contain multiple GitHub repos)
2. As the tech director/project leader, I want to be able to remove repos that are no longer relevant to the group or add a specific repo to the bot
3. As a pinus tech developer, I want the bot to automatically post about **every new pull request** to a specific repo that I make into the group and mention (@username) the person that is supposed to review my code, with a short description about my PR 
***

Be mindful that in your design, you should always think about how to make the bot scalable and easy to add new functionality as much as possible. However, within the scope of this project, the above requirements take priority first during the designing phase and implementation. 

## Technical Prerequisites 
The tools are not limited to these lists, but here are my suggestions to build a telegram bot (but again since the tech stacks are always evolving, feel free to include any tools of your choice)
1. Python (Preferred language, other possible [languages](https://core.telegram.org/bots/samples))
2. [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) (python telegram bot SDK, it even comes with tutorials and documentation)
3. [GitHub API](https://docs.github.com/en/rest/guides/getting-started-with-the-rest-api) (You can play around with postman or check other articles on how to use the APIs) 

## Development Process 

Please follow the steps listed here so that the tech director can track the progress and the direction of the project 
1. Understand the requirement of the project (scoping the project is really important, so you don't make unnecessary features) 
2. Skim through the resources, and find alternative tools that you want to use to develop the application 
3. **Provide the plan/designs to the tech director to be discussed**, whether the plan or the requirements are feasible (or why it's not feasible)
4. Starts development process with weekly sprint 
5. Documentation

If you have any questions, please contact Simon (Telegram handle: @simonjulianl)!

## Happy Programming!
