## During Development
During development, developers should run ESLint regularly and review any warnings that appear. Because the project is based on TypeScript, warnings should be checked carefully to determine whether they are actually relevant to the code being written.

The main expectation is that flagged issues should be resolved for the new code being added. Developers should focus on making sure that the parts they write are clean and meet the required standards.

If warnings come from older code or from unrelated parts of the application, they may be noted, but they should not distract from the current task. The priority is that the code introduced or modified by the developer is properly checked and does not create new quality issues.

Warnings related to explicit type checks, such as any, may be ignored when they do not reflect an actual issue in the project’s TypeScript usage. Since the project already relies on TypeScript, these warnings are not treated as the main indicator of code quality. The focus should remain on whether the written code is clear, consistent, and works properly within the existing TypeScript structure.
