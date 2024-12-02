## Django Coding Guidelines
[Click here for detailed Django coding guidelines](./Django%20Coding%20Guidelines) 
- **Models**: Define models clearly with appropriate field types and relationships.
  - Use `CharField` for short text data (e.g., names).
  - Use `ForeignKey` for establishing relationships between models.
- **Api**: Use class-based views for creating reusable components.
- **Testing**: Use `pytest` for writing unit tests
  - Organize tests into files like `test_models.py`, `test_views.py`, etc.
  - Write tests for each model, view, and form.

## TypeScript Coding Guidelines
[Click here for detailed TypeScript coding guidelines](./TypeScript%20Coding%20Guidelines) 
- **Type Safety**: Always define types for function parameters and return values to ensure type safety.
- **Async Programming**: Prefer using `async/await` over callbacks or raw promises for better readability and error handling.
- **Testing**: Use `Cypress` for end-to-end testing and ensure components are thoroughly tested.