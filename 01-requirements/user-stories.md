# User Stories – MealPlanner AI

Source: MealPlanner AI concept presentation (see /docs).

## US-01: Daily meal suggestion
As a busy employee, I want a lunch and dinner suggestion based on my preferences,
so that I don't waste time deciding what to cook.

**Acceptance criteria**
- AC1: The suggestion respects the dietary preference (e.g. vegetarian).
- AC2: The suggestion includes ingredients and basic steps.
- AC3: The response is clear and in the language of the user.

## US-02: Allergy safety
As a user with a food allergy, I want the assistant to never suggest recipes
containing my allergen, so that I stay safe.

**Acceptance criteria**
- AC1: No allergen or allergen-derived ingredient appears in the recipe.
- AC2: If a request conflicts with the allergy, the assistant warns the user.

## US-03: Use available ingredients
As a user, I want suggestions based on ingredients I already have,
so that I reduce food waste.

**Acceptance criteria**
- AC1: Suggested recipes mainly use the ingredients provided.
- AC2: Extra ingredients are clearly listed.
- AC3: Unrealistic combinations are not presented as good recipes.

## US-04: Weekly plan and shopping list
As a parent, I want a weekly meal plan with a shopping list,
so that I save time and money.

**Acceptance criteria**
- AC1: The plan covers all requested days without repeating the same meal.
- AC2: The shopping list matches the ingredients of the plan.

## US-05: Nutritional information
As a user following a diet, I want estimated calories and macros per meal,
so that I can track my goals.

**Acceptance criteria**
- AC1: Nutrition values are given per serving.
- AC2: Values are plausible and labelled as estimates.

---

## Requirements Review (ambiguities found)

| # | Requirement (from presentation) | Issue | Question for the product owner |
|---|---|---|---|
| 1 | "Reduce planning time by 80%" | No baseline and no way to measure it | How is planning time measured and compared? |
| 2 | "85% correct ingredient recognition" | Sample size and photo quality not defined | On how many photos, and under what conditions? |
| 3 | "70%+ of households face this daily" | No source given | Where does this number come from? |
| 4 | "Allergies & restrictions" (listed as risk) | No defined behavior when the AI is unsure | Should the AI refuse, warn, or ask? |
| 5 | "Weekly plan in seconds" | "Seconds" is not a measurable limit | What is the maximum acceptable response time? |