# Problem-Solution Fit Ranker

A vector function that ranks startup ideas by the strength of their problem-solution fit.

## Overview

Problem-solution fit is the foundation of any successful startup. This function evaluates whether a proposed solution genuinely addresses a real problem in a meaningful way. It accepts an array of startup ideas and returns a probability distribution ranking them by fit strength.

## Input

Each item in the input array contains two fields:

- **`what_company_will_make`**: Description of the product or solution the company will build
- **`why_pick_idea`**: The founder's reasoning for choosing this idea, revealing domain expertise and personal connection

## Evaluation Dimensions

The function evaluates problem-solution fit across five dimensions using a 5-point scale:

### 1. Problem Reality
*Does this problem actually exist in identifiable people's lives?*

Evaluates whether the problem is concrete and observable versus abstract and theoretical. Looks for specific behaviors, workarounds, and evidence of discovery through observation rather than armchair theorizing.

### 2. Problem Intensity
*Is this daily acute pain or occasional mild inconvenience?*

Assesses frequency, severity, urgency, coping costs, and emotional dimension of the problem. Hair-on-fire problems score higher than background noise.

### 3. Solution Directness
*Does the solution address root causes, not just symptoms?*

Evaluates whether the solution attacks fundamental causes with a clear mechanism. The best solutions feel inevitable given the problem description.

### 4. Founder Domain Expertise
*Does the reasoning reveal deep understanding and personal connection?*

Analyzes the `why_pick_idea` for firsthand experience, insider vocabulary, nuanced understanding, historical awareness, and authentic motivation versus market-driven opportunism.

### 5. Solution Elegance
*Does the solution feel like the logical, inevitable answer?*

Assesses conceptual compression, mechanism efficiency, natural fit to the domain, user model alignment, and "obvious in hindsight" quality.

## Output

Returns a probability distribution (array of numbers summing to ~1) where higher values indicate stronger problem-solution fit. Ideas with real, painful problems addressed by direct, elegant solutions from experienced founders will score highest.

## Use Cases

- **Accelerator Applications**: Rank applicant ideas by problem-solution fit
- **Investor Screening**: Initial triage of startup pitches
- **Founder Self-Assessment**: Compare multiple idea directions
- **Mentorship Programs**: Identify ideas needing problem or solution refinement
