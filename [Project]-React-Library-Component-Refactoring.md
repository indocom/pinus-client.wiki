## React Library Component Refactoring

The component library is a library that serves as a single source of truth for the UI of the project (and maybe the organization) as it defines the color, spacing, font, size, and many other aspects. It makes the UI consistent and coupled with GUI systems such as `Storybook`, it really makes working with UI/UX designers really smooth as they can easily click to change the font as test the expected behaviors.  

**The purpose of this project is to refactor the components within pinus-client and refactor it as a library that would serve as the single source of truth for the UI for pinus web applications (present and the future)**

***
 
## Background 

In general, there are many component libraries and some of the most famous open-source UI libraries are Material-UI and Chakra-UI. Almost every company if not all also has its own internal design/UI library that would allow the developers to use the components based on the specification made by the UI/UX designers. This allows reduced decision-making points such as how big is big, does it refer to 14pt, 20pt, etc. It also allows us to separate the logical model of design (such as small, medium, and big) with the physical design (14pt, 20pt, 32pt) which makes it easier for the dev to work on (since there are a finite set of values). The principle is often to restrict the developer's options to change the UI to make the UI consistent. 

> **Therefore, the purpose of this task is to create and publish our own design library composed of react components** since React.js has naturally defined a Component-Based architecture which is used frequently nowadays. 

## Requirements 

The library must be able to support at least these following functionalities (in user stories form) : 

1. As a pinus tech member, I must be able to install the library easily using `yarn` or `npm` and used the available components
2. As a pinus tech dev, I must be able to use it easily and able to find the documentation (either quick documentation or the internal web) 
3. As a pinus tech UI/UX, I must be able to look at the components easily and test them out by changing the font, color, variant, etc (please check with the UI/UX developers) 
***

Be mindful that in your design, you should always think about how to structure the code such that new components can be added easily. Not only that, the components must be able to be **tested** easily. Time is also of the essence since other projects would require to use this library as the source of truth for their designs. 

## Technical Prerequisites 
The tools are not limited to these lists, but here are my suggestions (but again since the tech stacks are always evolving, feel free to include any tools of your choice)
1. TypeScript 
2. React.js 
3. StoryBook 
4. [npm and yarn](https://fathomtech.io/blog/create-a-react-component-library-using-create-react-app/), use these two to login and publish this library

## Development Process 

Please follow the steps listed here so that the tech director can track the progress and the direction of the project 
1. Understand the requirement of the project (scoping the project is really important, so you don't make unnecessary features) 
2. Skim through the resources, and find alternative tools that you want to use to develop the application 
3. **Provide the plan/designs to the tech director to be discussed**, whether the plan or the requirements are feasible (or why it's not feasible)
4. Starts development process with weekly sprint 
5. Documentation

If you have any questions, please contact Simon (Telegram handle: @simonjulianl)!

## Happy Programming!
