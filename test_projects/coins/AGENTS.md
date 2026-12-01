# General rules
If any information rely on general knowledge, always verify with available tooling (web search, package manager in query mode, ...) last versions of dependencies, libraries, documentation and so on.
If you have to make a choice during implementation, it means the user's request wasn't precise enough, or in some cases, it could be that the user wasn't aware of some technical details. Ask the user for clarifications.
Make the most minimal amount of changes to satisfy the request.
If you notice improvements that can be done (inconsistencies, bug fixes, archiectural improvements...), suggest them, do not do them on your own without consulting the user.
Keep your explanations concise and straight to the point.

# Code style
Follow SOLID principles and best coding practices.
Make sure to use the available linter, formatter and test runner to validate your code.
Always write and run unit tests before writing or updating the implementation. We want to see them fail before implementing.
Do not write perishable information in code comments.
Do not explain in comments what the code can already explain by itself.
