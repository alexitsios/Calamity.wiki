**This page is in development. Ignore for now.**

The terms `Standards`, `Guidelines`, and `Conventions` are used interchangeably throughout this document.

# C# Unity Coding Standards

- An important document for programmers to review and reference throughout development.
- It's important to note that these are `Guidelines`, _not rules_. 
- It's a tool to help us all work together efficiently.
  - Any member of the team may suggest changes to the guidelines at any point during development.
  - Suggested changes will be discussed and finalized after consensus with the team.
  - Let's make something that works best for all of us.

## What are coding standards and guidelines and why do we need them?

Coding guidelines help ensure that code is consistent and easy to understand, regardless of which team member wrote it. This leads to faster code comprehension and improved productivity, especially for team members with less experience. The goal is to be able to read and understand code at a glance. It should be easily understandable even by those who do not know programming. The guidelines also serve as a good starting point for new team members to quickly understand our code structure. Additionally, adhering to coding guidelines can reduce the time spent on reading and understanding code, which can ultimately lower maintenance costs and development time. Overall, coding guidelines benefit both individuals and the team as a whole.

**Benefits of coding standards:**

- Improves ease of team integration and code comprehension.
- Enhances code quality, efficiency, and ease of maintenance.
- Simplifies code complexity.
- Decreases development cost and time.

**Drawbacks of not establishing clear coding standards:**

- Each team member may adopt their own coding styles.
- Creates a more complex codebase structure.
- Difficulties in maintaining and debugging code. 
- Increased development time and time for code comprehension.
- Can result in reduced team motivation and burnout.

### Code Refactoring

- Don't go out of your way to change the existing code base to fit the guidelines.
- Apply guidelines to every new line of code and every area of the code you work with moving forward.
- Goal is not to undo finished work or waste time redoing what's already done.
- Code must conform to guidelines for new pull requests to be merged.

# ----- HERE DOWN IS STILL UNDER CONSTRUCTION -----
## Git Merging and Pull Requests

- Process

## Naming conventions
- Use PascalCase for class names, e.g. `PlayerController`.
- Use camelCase for method and variable names, e.g. `moveSpeed`.
- Prefix private fields with an underscore, e.g. `_health`.

## Code formatting
- Use tabs for indentation.
- Use braces on a new line, e.g.

```c#
void ExampleMethod()
{
    // code here
}
```

- Use one statement per line.

## Commenting
- Use XML documentation comments for all public methods and fields.
- Use inline comments sparingly and only when necessary.

## Unity specific conventions
- Use the `SerializeField` attribute to expose private fields to the Unity Inspector.
- Use the `HideInInspector` attribute to hide public fields from the Unity Inspector.
- Use the `OnValidate` method to validate and update the state of objects in the Unity Inspector.

## Coding best practices
- Follow SOLID principles, such as Single Responsibility Principle and Open/Closed Principle.
- Use dependency injection to reduce coupling between classes.
- Use object pooling to reduce garbage collection and improve performance.
- Avoid using static variables, unless absolutely necessary.
- Use enums and constants instead of magic strings and numbers.

## Git and version control
- Follow a branching model such as Gitflow.
- Use descriptive commit messages.
- Pull frequently and merge changes regularly to avoid merge conflicts.
- Use code reviews to ensure quality and consistency.