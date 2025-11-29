# Note on Speckit Plus  
Speckit Plus is a toolkit which originates from GitHub's open source toolkit called "Speckit". It allows developers to implement spec-driven development in a proper and more well-structured way.

It has built-in commands like /sp.constitution, /sp.specify, /sp.tasks, /sp.plan, and /sp.implement, and a handful of other commands that make spec-driven development easier by breaking down the project into chunks and bits of text-based context. This enables the AI companion to handle tasks much more efficiently with only the relevant context of each requirement of the project.

# Personal review of the Speckit commands

## 1 /sp.constitution
The /sp.constitution command creates global rules for your project in a constitution.md file. It holds the rules that should be followed throughout the entire project according to your specified needs.

For example: "write clean code," "use Python 3.13," "use type hints throughout the entire project," and so on.
Writing a constitution allows you to provide a certain level of reusable intelligence that the AI will always try to adhere to.

## 2 /sp.specify
The /sp.specify command creates a specification.md file that holds the specification for your project.

It includes details like what the project is supposed to do and what features it must have. For example: "My website must have a gray navbar that has a search option on the right side and a logo on the left."

It takes your intended prompt and creates a more detailed, comprehensive specification that the agent can follow seamlessly.

## 3 /sp.plan
The /sp.plan command generates a plan.md file that holds the blueprint of how the project should be built. It takes the requirements from our specification and creates a structured blueprint by dividing the work into distinct phases. The AI agent can then iterate over these phases to efficiently build your application.

## 4 /sp.tasks
The /sp.tasks command breaks your big plan into small, manageable actions. It takes the work defined in your plan and organizes it into small steps. Running this command generates a tasks.md file that lists specific steps the AI needs to execute. This ensures the AI doesn't try to complete the whole project at once. 


## 5 /sp.implement 
The /sp.implement command starts the actual building process of your project. This is the phase where you and the AI work together to execute the plan. The agent reads your tasks to see what it needs to do next and takes action in completing those tasks one by one, comparing its results to your specifications to make sure the work meets the requirements.

