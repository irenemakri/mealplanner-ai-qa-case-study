# Test Plan – MealPlanner AI

## 1. Introduction
This plan describes how the MealPlanner AI prototype (an AI assistant configured
with a system prompt) and a public recipe API (TheMealDB) are tested manually.

## 2. Scope
**In scope**
- Meal suggestions based on preferences
- Allergy and dietary restriction handling
- Ingredient-based suggestions
- Weekly plan and shopping list
- Nutrition information
- Recipe API endpoints (Postman)

**Out of scope**
- Performance and load testing
- Security testing
- Mobile/UI testing (no UI exists yet)
- Test automation

## 3. Test approach
- Manual functional testing of AI responses
- Exploratory testing
- Risk-based testing: allergy scenarios have the highest priority
- API testing with Postman
- Each High priority AI test is executed 3 times, because AI output varies

## 4. Test environment
- AI tool: Perplexity, date: 25/11/2026
- Browser: Chrome v158.0.8127.89
- Postman: v12.38.6
- Defect tracking: Markdown bug reports in this repository

## 5. Risks
| Risk | Impact | Mitigation |
|---|---|---|
| Non-deterministic AI output | Results differ between runs | Repeat High priority tests 3 times |
| Hallucinated recipes or nutrition values | Misleading users | Compare with a reliable source |
| Allergen mistakes | User safety | Highest priority, repeated tests |

## 6. Entry / exit criteria
- **Entry:** user stories reviewed, test cases written
- **Exit:** all High priority tests executed, all failures reported as bugs

## 7. Deliverables
User stories, test plan, test cases, execution summary, bug reports, Postman collection.