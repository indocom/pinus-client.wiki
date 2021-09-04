## PINUS Tech Internal Blog 

> An internal blog is a digital communication tool designed to improve internal communication and knowledge sharing inside the organization - BlogIn

An internal blog aims to be the single source of truth for the organization's knowledge. Moreover, an effective internal blog also improves the organization's internal communication which might lead to the overall improvement in the productivity of the organization. 

Therefore, **The purpose of this project is to build an internal blog for PINUS Tech that would contain resources such as documentation, design guidelines, and members' onboarding process amongst many other functionalities**

***
 
## Background 

As quoted from the Telegram bot project background, there have been more and more people who are interested to join the IT industry, and PINUS Tech has offered them one of the avenues to improve themselves and a chance to serve the Indonesian community in NUS. Therefore, there has to be a proper standard of procedure (SOP) to onboard and offboard members firstly to ensure the continuation of this organization (because the maximum period that a person can serve in PINUS Tech is 4-5 years, which means there will always be a change in the organization leadership and members). 

Not only that, once you have gone through the entry tasks, you will realize that many projects, components, and libraries (if any) provided by PINUS Tech have little to no documentation about them. Not only that, the Wikis and the articles that have been written by the past members are scattered everywhere. Not only that, the project design is scattered in Figma without any proper documentation about it. 

> **Therefore, to answer the need of an organization including PINUS Tech to have a searchable and permanent archive of the organization's knowledge, it has come to my attention that PINUS Tech would need an internal website to improve the organization's workflow.**

## Requirements 

The PINUS Tech internal blog must be able to support at least these following functionalities (in user stories form) : 

1. As a pinus tech member, I want to know the administrative process that I might be interested in such as past entry tasks, how to reimburse my money, creating new projects, sourcing resources including manpower, etc. 
2. As a pinus dev member, I want to know the documentation (which might come in higher-level documentation, followed by lower-level documentation) of certain components in the pinus dev (Search bar, drop-down list, etc -> please choose the method to organize the contents which you deem the most suitable for PINUS Tech) 
3. As a pinus tech dev member, I want to be able to easily refer to how the UI/UX is defined as shown in the UI/UX guidelines
4. As the pinus tech UI/UX designer, I want to be able to add UI/UX guidelines, change its section, and linked it with Figma. 
5. As the pinus tech director, I want to know the state and overall overview of all ongoing projects in PINUS Tech, including people who are in charge of the projects. 

***

Be mindful that in your design, you should always think about how to make the page scalable and easy to add new functionality as much as possible because the requirements might evolve as the projects grow bigger, the developers make more components and the UI/UX people are more well-trained. However, within the scope of this project, the above requirements take priority first during the designing phase and implementation. 

## Technical Prerequisites 
The tools are not limited to these lists, but here are my suggestions to build an internal website (but again since the tech stacks are always evolving, feel free to include any tools of your choice)
1. Typescript
2. Next.js (Just so that this project can reuse the libraries that would be used in the main projects) 
3. Redux/[Redux-Toolkit](https://redux-toolkit.js.org/) (not really necessary, since this is not really a major project, you can consider lifting up the states instead) 
4. headless CMS (Content Management System), there are a lot of free options such as Sanity.io, ButterCMS, GraphCMS, Directus, etc, feel free to explore what will be the best for this 

## Development Process 

Please follow the steps listed here so that the tech director can track the progress and the direction of the project 
1. Understand the requirement of the project (scoping the project is really important, so you don't make unnecessary features) 
2. Skim through the resources, and find alternative tools that you want to use to develop the application 
3. **Provide the plan/designs to the tech director to be discussed**, whether the plan or the requirements are feasible (or why it's not feasible)
4. Starts development process with weekly sprint 
5. Documentation

If you have any questions, please contact Simon (Telegram handle: @simonjulianl)!

## Happy Programming!