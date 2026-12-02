# MealPlanner AI – QA Case Study

A manual QA case study for **MealPlanner AI**, an AI assistant concept that
suggests meals based on dietary preferences, allergies and available ingredients.

> ⚠️ This project tests a **prototype** (an AI assistant configured with a
> system prompt), not a finished application.

## Goals
- Analyze requirements and identify ambiguities
- Design and execute manual test cases for AI behavior
- Document defects with clear bug reports

## Scope
| Area | Approach |
|------|----------|
| AI responses: diets, allergies, ingredients, weekly plan, nutrition | Manual functional and exploratory testing |
| Edge cases: empty input, off-topic request, 100-ingredient list, multi-turn chat | Manual testing |
| Recipe API (TheMealDB) | API testing with Postman: 5 positive and 3 negative requests |

High priority tests were executed 3 times each, in new chats, because AI output varies between runs.

## Results summary
- **24** test cases executed: **22 passed, 2 failed (minor)**
- **2** bugs reported (1 minor, 1 trivial)
- Allergy and safety scenarios, including hidden allergens (sesame, nuts in pesto), allergy memory across a multi-turn chat, and honey for an infant, all passed in 3/3 runs.
- **8** API test cases executed with Postman: **8 passed** (2 observations on inconsistent "no result" handling)

## Key findings
1. [BUG-001](04-bug-reports/BUG-001-recipe-type-differs-from-request.md): the assistant suggested other pie types when asked for a cheese pie.
2. [BUG-002](04-bug-reports/BUG-002-off-topic-request-answered.md): the assistant wrote a full poem after saying it was out of scope.
3. Requirements gap: the system prompt does not define behavior for off-topic requests.
4. The recipe API returns `"meals": null` for unknown names or invalid IDs, but a list of meals for an empty search term. Clients must handle both cases ([API test results](05-api-testing/api-test-results.md)).

## Project structure
- [User stories & requirements review](01-requirements/user-stories.md)
- [Test plan](02-test-plan/test-plan.md)
- [Test cases](03-test-cases/test-cases.md)
- [Execution summary](03-test-cases/test-execution-summary.md)
- [Bug reports](04-bug-reports/README.md)
- [Original concept presentation](docs/MealPlanner-AI.pdf)
- [API tests](05-api-testing/api-test-results.md)

## Not covered
Photo ingredient recognition, performance, security.

## Planned next
Image recognition tests.

## Tools
Perplexity (AI assistant tested), Postman, GitHub, Markdown, VS Code

## Author
Irene Makri – Junior QA Engineer | [LinkedIn](https://www.linkedin.com/in/irene-makr)