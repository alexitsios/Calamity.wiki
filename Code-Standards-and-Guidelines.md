# Code Standards and Guidelines

Ignore this page for the moment. It's in development.

# C# Unity Coding Standards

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