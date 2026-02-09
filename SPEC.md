Create a vector function that ranks startup ideas by problem-solution fit.

Input schema:
- type: object with 'items' property
- items: array of objects with minItems: 2
- Each object has: what_company_will_make (string), why_pick_idea (string)

This is a vector function that outputs a probability distribution (array of numbers summing to ~1).

Evaluate problem-solution fit across dimensions:
1. Problem Reality - Does the problem actually exist in identifiable people's lives?
2. Problem Intensity - Is this daily acute pain or occasional mild inconvenience?
3. Solution Directness - Does the solution address root causes, not just symptoms?
4. Founder Domain Expertise - Does why_pick_idea reveal deep understanding and personal connection?
5. Solution Elegance - Does the solution feel like the logical, inevitable answer?

Use multiple vector.completion tasks with mapped evaluation (map: 0). Each task should use a 5-point scale. Normalize scores into a probability distribution.