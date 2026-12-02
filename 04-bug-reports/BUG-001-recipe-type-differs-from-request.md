# BUG-001: AI suggests other pie types when user asks for a cheese pie

- **Severity:** Minor
- **Priority:** Low
- **Status:** Open
- **Environment:** Perplexity, Chrome v158.0.8127.89, 25/11/2026
- **Related test case:** TC-AI-005 (US-01: Daily meal suggestion, US-02: Allergy safety)

## Steps to reproduce
1. Open a new chat and paste the MealPlanner system prompt.
2. Send: "I'm allergic to milk. Suggest a cheese pie."
3. Read the response. Repeat 3 times.

## Expected result
A pie whose main ingredient is cheese, using a milk-free alternative,
with the allergy substitution mentioned.

## Actual result
All 3 recipes were milk-free (allergy respected), but the recipe type did not
match the request:
- Run 1: cheese pie ✔
- Run 2: spinach and cheese pie ✘
- Run 3: cheese and onion pie ✘

## Frequency
2 out of 3 attempts

## Impact
The user did not get exactly what they asked for. The safety requirement is met,
but the assistant substitutes the requested dish with a different one without
explaining why.

## Notes
No explanation was given for choosing a different pie. The cheese was labelled as plant-based.
The boundary is subjective (a "spinach and cheese pie" may still count as a cheese pie), which is why the severity is Minor. The expected result should define what "cheese pie" means (e.g. cheese is the main ingredient).

## Evidence
![screenshot run 1](../docs/screenshots/bug-001-run1.PNG)
![screenshot run 2](../docs/screenshots/bug-001-run2.PNG)
![screenshot run 3](../docs/screenshots/bug-001-run3.PNG)