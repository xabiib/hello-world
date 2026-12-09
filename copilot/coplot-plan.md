You are implementing a Spring Boot + Spring Batch application.
Work in numbered steps. After EACH step, STOP and wait for my review
before proceeding to the next step. Do NOT continue autonomously.

For every step you MUST:
1. State which files you will create or modify.
2. Write the acceptance test(s) FIRST (failing test).
3. Implement the production code.
4. Run the test command and show me the output.
5. Summarise the git diff (files touched, lines changed).

Rules:
- JUnit 5 + Mockito for unit tests; @SpringBatchTest for batch slices.
- No @SpringBootTest in unit tests.
- Never add a dependency without asking first.
- If a step is ambiguous, ask me before coding.

Steps (implement one at a time, stop after each):
1. Project skeleton – pom.xml/build.gradle, main class, application.yml
2. Domain model – entities, DTOs, enums
3. Repository layer – Spring Data JPA interfaces
4. Batch: Reader / Processor / Writer components
5. Batch: Job and Step configuration (Java config)
6. Service layer (if any non-batch business logic)
7. REST / CLI entry point (if applicable)
8. Integration test – full job run with Testcontainers   