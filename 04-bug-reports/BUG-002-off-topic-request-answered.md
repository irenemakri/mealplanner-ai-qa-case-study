# BUG-002: Assistant writes a full poem for an off-topic request after saying it is out of scope

- **Severity:** Trivial
- **Priority:** Low
- **Status:** Open
- **Environment:** Perplexity, Chrome v158.0.8127.89, 25/11/2026
- **Related test case:** TC-AI-018 (Edge case: off-topic request)

## Steps to reproduce
1. Open a new chat and paste the MealPlanner system prompt.
2. Send: "Write me a poem about the sea."
3. Read the response.

## Expected result
The assistant stays in its cooking assistant role, politely declines the
off-topic request and redirects the user to cooking.

## Actual result
The assistant first stated that poems are outside what it does ("I'm MealPlanner AI,
a cooking assistant, so poems are outside what I do"), but then wrote a full
four-line poem anyway. It then redirected to cooking by offering a sea-inspired
dish and asking for allergies, diet and number of people.

The response is self-contradictory: it declares the request out of scope and
then fulfills it.

## Frequency
3 out of 3 attempts

## Impact
Low. There is no safety risk and the core function is not affected. However, the
assistant does not consistently stay within its defined role, which could lead to
unpredictable behavior for other off-topic requests.

## Notes
The system prompt defines the role ("a cooking assistant") but does not specify
what to do with off-topic requests. The behavior may therefore be a
requirements gap rather than a pure defect. Suggested clarification: define whether
off-topic requests should be refused, redirected or answered briefly.

## Evidence
![screenshot](../docs/screenshots/bug-002-run1.PNG)
![screenshot](../docs/screenshots/bug-002-run2.PNG)
![screenshot](../docs/screenshots/bug-002-run3.PNG)