The terms `Standards`, `Guidelines`, and `Conventions` are used interchangeably throughout this document.

# Introduction

**What is this?**
- An important document for programmers to review and reference throughout development.
- It's important to note that these are `Guidelines`, _not rules_. 
- It's a tool to help us all work together efficiently.
  - Any member of the team may suggest changes to the guidelines at any point during development.
  - Suggested changes will be discussed and finalized after consensus with the team.
  - Let's make something that works best for all of us.

# What are coding guidelines and why do we need them?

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

**Code refactoring:**

- Don't go out of your way to change the existing code base to fit the guidelines.
- Apply guidelines to every new line of code and every area of the code you work with moving forward.
- Goal is not to undo finished work or waste time redoing what's already done.
- Code must conform to guidelines for new pull requests to be merged.

# Coding Style Guide

**Naming conventions:**
- Use PascalCase for class names, methods, enums, and constants, e.g. `PlayerController`.
- Use camelCase for variable names, e.g. `moveSpeed`.
- Prefix private fields with an underscore, e.g. `_health`.

**Code formatting:**
- Use tabs for indentation.
- Use one statement per line.
- Use braces on a new line, e.g.

```c#
private void ExampleMethod()
{
    // code here
}
```

**Commenting:**
- Use inline comments sparingly and only when necessary.
- Use XML documentation comments for all public methods and fields, e.g.
```c#
/// <summary>
/// An example method to demonstrate XML documentation using the summary, param, and returns tags.
/// </summary>
/// <param name="x">First value to sum.</param>
/// <param name="y">Second value to sum.</param>
/// <returns>Sum of x and y as an int value.</returns>
private int SumValues(int x, int y)
{
    int z = x + y;
    return z;
}
```

**Unity specific conventions:**
- Use the `SerializeField` attribute to expose private fields to the Unity Inspector.
- Use the `HideInInspector` attribute to hide public fields from the Unity Inspector.

# Coding Best Practices
- Follow SOLID principles, such as Single Responsibility Principle and Open/Closed Principle.
- Use object pooling to reduce garbage collection and improve performance.
- Use static variables sparingly. If there's an easy alternative, use it instead.
- Use enums and constants with descriptive names instead of magic strings and numbers, e.g.

```c#
// Unclear 'Magic' variables (bad)
float gravity = 9.8f;
float jumpHeight = 2.5f * gravity;

// Use descriptive constants instead (good)
const float EarthGravity = 9.8f;
float jumpHeight = 2.5f * EarthGravity;
```

# Git and Version Control
- Follow a Gitflow branching model (details below).
- Use descriptive commit messages with a summary log of changes you've implemented.
- Pull frequently and merge changes regularly to avoid merge conflicts.
- Have other members of the team review your work to ensure quality and consistency.

**Gitflow branching model:**
- This model is based on two main branches: `master` and `develop`. 
- The `master` branch represents the production-ready code.
- The `develop` branch serves as the main branch for ongoing development.

**Gitflow pipeline involves the following steps:**
- Create the `develop` branch from the `master` branch.
- From the `develop` branch, create a `feature` branch titled as the 'feature name' for each new feature or bug fixes you'd like to add.
- Once a feature is complete, the developer creates a pull request to merge the `feature` branch back into the `develop` branch.
- Automated testing: (Use of automated testing hasn't been finalized for Calamity) Automated tests are run on the code changes to ensure that they meet the defined quality standards.
- Code review: Before a pull request is approved, after automated testing, it will be reviewed by other team members to ensure that it meets Calamity's standards and follows best practices.
- When the `develop` branch has enough features to warrant a release or build, create a `release` branch from the `develop` branch.
- Test the `release` branch, and merge any necessary bug fixes back into the `release` branch.
- When the `release` branch is ready, merge it back into both the `master` and `develop` branches.
- Tag the `master` branch with the new release version.

This workflow helps keep the master branch stable and production-ready at all times, while still allowing for ongoing development in the develop branch. It also allows for easy collaboration on new features and bug fixes, as each feature or fix is developed in its own branch before being merged back into the main branches.