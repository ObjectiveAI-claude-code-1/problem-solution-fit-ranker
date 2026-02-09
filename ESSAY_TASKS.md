# Problem-Solution Fit Ranker: Task Definitions

This document defines the individual evaluation tasks that comprise the problem-solution-fit-ranker function. Each task is a `vector.completion` that evaluates a specific aspect of problem-solution fit, producing a probability distribution across all input items.

The input for each task consists of startup idea objects containing:
- `what_company_will_make`: Description of the product/solution
- `why_pick_idea`: The founder's reasoning for choosing this idea

---

## Dimension 1: Problem Reality

These tasks evaluate whether the problem described actually exists in identifiable people's lives.

### Task 1.1: Concrete Problem Evidence

**Purpose:** Evaluate whether the startup idea points to specific, observable pain points experienced by real people, as opposed to abstract assertions or invented problems.

**What to assess:**
- Does the description reference specific, observable behaviors or situations?
- Can we identify real humans who would experience this problem today?
- Does it avoid vague assertions like "businesses need efficiency" in favor of specific observations like "sales teams spend 40% of their time on data entry"?
- Is the problem described with enough texture that we can imagine when and where it occurs?

**Signal strength:** Ideas that describe concrete, witnessed problems score higher than those built on theoretical or assumed pain points.

---

### Task 1.2: Problem Specificity

**Purpose:** Evaluate whether the problem is described with sufficient precision to generate a concrete solution, rather than being too abstract or broadly defined.

**What to assess:**
- Can we imagine the specific moment this problem occurs in someone's day?
- Is the problem narrow enough to have a focused solution, but meaningful enough to matter?
- Does the description reveal the texture of the problem—triggers, context, frequency?
- Would two people reading this description have the same understanding of what problem is being solved?

**Signal strength:** Precisely articulated problems score higher than abstract or overly broad problem statements.

---

### Task 1.3: Behavioral Evidence of Problem

**Purpose:** Evaluate whether there is evidence that people are already doing workarounds, hacks, or suboptimal behaviors that reveal the problem's existence.

**What to assess:**
- Are people currently using spreadsheets, manual processes, or cobbled-together solutions for this?
- Does the founder reference existing behaviors that reveal unmet needs?
- Is there evidence of active problem-solving attempts, even if inadequate?
- Do people already spend time, money, or energy coping with this problem?

**Signal strength:** Problems with visible workaround behaviors score higher than problems with no evidence of current coping.

---

### Task 1.4: Discovered vs. Invented Problem

**Purpose:** Evaluate whether the problem appears to have been discovered through observation or invented through armchair theorizing.

**What to assess:**
- Does the articulation suggest firsthand observation ("I noticed that..." "When working with X, I saw...")?
- Does it read like field research or desk research?
- Is there a difference between what the founder thinks should be a problem and what actually is a problem?
- Does the language suggest the founder has witnessed this problem in the wild?

**Signal strength:** Discovered problems rooted in observation score higher than theorized problems.

---

## Dimension 2: Problem Intensity

These tasks evaluate how urgent, severe, and painful the problem is.

### Task 2.1: Problem Frequency

**Purpose:** Evaluate how often this problem manifests in the target users' lives—daily pain versus occasional inconvenience.

**What to assess:**
- Is this a problem that occurs daily, weekly, monthly, or rarely?
- Does the frequency create urgency to seek solutions?
- Would users think about this problem regularly or only occasionally?
- Does the description suggest persistent, recurring pain?

**Signal strength:** Daily or high-frequency problems score higher than rare or occasional problems.

---

### Task 2.2: Problem Severity

**Purpose:** Evaluate the consequences when this problem occurs—does it cost significant money, time, reputation, or emotional wellbeing?

**What to assess:**
- What are the tangible costs when this problem manifests?
- Does the description reveal significant consequences (lost deals, wasted hours, compliance violations, customer churn)?
- Is this a minor irritation or a significant cost center?
- Would solving this problem create measurable, meaningful value?

**Signal strength:** Problems with severe, quantifiable consequences score higher than minor irritations.

---

### Task 2.3: Problem Urgency

**Purpose:** Evaluate how urgently the problem must be resolved when it occurs—does it demand immediate attention or can it wait indefinitely?

**What to assess:**
- When the problem occurs, how quickly must it be addressed?
- Are there time-sensitive consequences (deadlines, cascading failures, regulatory requirements)?
- Does the problem create natural forcing functions for action?
- Would users drop everything to solve this, or put it off indefinitely?

**Signal strength:** Time-sensitive, urgent problems score higher than problems that can be deferred.

---

### Task 2.4: Current Coping Cost

**Purpose:** Evaluate what people currently spend (in time, money, or energy) dealing with this problem—high coping costs signal high willingness to pay for solutions.

**What to assess:**
- Are people already investing resources to address this problem?
- What are the current costs of workarounds or suboptimal solutions?
- Does the founder articulate what people currently sacrifice to cope?
- Would a solution replace significant existing expenditure?

**Signal strength:** Problems with high current coping costs score higher than problems where people invest nothing.

---

### Task 2.5: Emotional Dimension

**Purpose:** Evaluate whether the problem creates frustration, anxiety, embarrassment, or fear—emotional problems drive behavior change more powerfully than purely rational inefficiencies.

**What to assess:**
- Does the problem description reveal emotional stakes?
- Would experiencing this problem create frustration, stress, or anxiety?
- Is there embarrassment, reputational risk, or fear associated with the problem?
- Does the founder demonstrate understanding of how this problem feels, not just what it costs?

**Signal strength:** Problems with strong emotional dimensions score higher than purely rational inefficiencies.

---

## Dimension 3: Solution Directness

These tasks evaluate whether the solution directly addresses the root cause of the problem.

### Task 3.1: Root Cause Targeting

**Purpose:** Evaluate whether the solution attacks the fundamental cause of the problem or merely treats symptoms.

**What to assess:**
- Does the solution eliminate the source of pain, or just make the pain more manageable?
- Would this solution make the problem go away, or just reduce its impact?
- Is this addressing cause or consequence?
- Would users still experience the underlying problem, just less severely?

**Signal strength:** Solutions that eliminate root causes score higher than symptom treatments.

---

### Task 3.2: Logical Inevitability

**Purpose:** Evaluate whether the solution feels like the obvious, natural answer to the stated problem—or whether it requires logical leaps and qualifications to connect problem to solution.

**What to assess:**
- Given the problem as described, does this solution feel inevitable?
- Can you explain in one sentence why this solution solves this problem?
- Does understanding the connection require multi-step reasoning?
- Would someone hearing the problem naturally arrive at this type of solution?

**Signal strength:** Solutions that are the natural inverse of the problem score higher than solutions requiring explanation.

---

### Task 3.3: Mechanism Clarity

**Purpose:** Evaluate whether it is immediately clear how the solution solves the problem—opaque mechanisms suggest either indirect solutions or poor articulation.

**What to assess:**
- Is the mechanism by which the solution solves the problem obvious?
- Does understanding require extensive explanation of how A leads to B leads to C?
- Can someone quickly understand the causal chain from solution to resolved problem?
- Is there transparency in how value is created?

**Signal strength:** Solutions with clear, transparent mechanisms score higher than opaque or complex causal chains.

---

### Task 3.4: Scope Matching

**Purpose:** Evaluate whether the solution's scope appropriately matches the problem's scope—oversized solutions to narrow problems suggest solution-seeking; undersized solutions to broad problems suggest insufficient ambition.

**What to assess:**
- Does the solution's ambition match the problem's scale?
- Is this a full-stack solution to a narrow problem (over-engineering)?
- Is this a narrow feature addressing a systemic problem (under-scoping)?
- Does the solution feel appropriately sized for the problem articulated?

**Signal strength:** Solutions with well-matched scope score higher than mismatched scope in either direction.

---

## Dimension 4: Founder Domain Expertise

These tasks evaluate whether the founder's reasoning reveals deep understanding and personal connection to the problem space.

### Task 4.1: Experiential Evidence

**Purpose:** Evaluate whether the founder reveals firsthand experience with the problem—"when I was doing X, I encountered Y" versus "I researched and discovered that..."

**What to assess:**
- Does the `why_pick_idea` reveal personal experience with the problem?
- Is there evidence of having lived through this pain, not just studied it?
- Does the founder describe the problem from the inside rather than observing from outside?
- Are there specific anecdotes or personal narratives that demonstrate direct experience?

**Signal strength:** Founders with firsthand problem experience score higher than researchers or theorizers.

---

### Task 4.2: Nuanced Understanding

**Purpose:** Evaluate whether the reasoning reveals awareness of subtleties, edge cases, and non-obvious dynamics in the problem space.

**What to assess:**
- Does the founder demonstrate knowledge of complications and edge cases?
- Is there evidence of understanding why obvious solutions haven't worked?
- Does the reasoning reveal layers of understanding beyond surface observations?
- Are there insights that would only be visible to someone deeply familiar with the space?

**Signal strength:** Nuanced, layered understanding scores higher than surface-level observations.

---

### Task 4.3: Insider Language

**Purpose:** Evaluate whether the founder uses the vocabulary of someone who has lived the problem versus the vocabulary of an outsider looking in.

**What to assess:**
- Does the language feel native to the problem domain?
- Are there precise, domain-specific terms used naturally?
- Does the vocabulary suggest insider status or outsider research?
- Would a genuine practitioner in this space recognize the founder as a peer?

**Signal strength:** Natural insider vocabulary scores higher than outsider or academic language.

---

### Task 4.4: Historical Awareness

**Purpose:** Evaluate whether the founder knows what has been tried before and why previous solutions succeeded or failed.

**What to assess:**
- Does the `why_pick_idea` reference previous attempts and their shortcomings?
- Is there awareness of the graveyard of failed solutions in this space?
- Does the founder understand what has changed to make this attempt different?
- Is there demonstrated knowledge of the competitive and historical landscape?

**Signal strength:** Awareness of historical context and failed attempts scores higher than apparent ignorance of what's been tried.

---

### Task 4.5: Insight Density

**Purpose:** Evaluate whether the `why_pick_idea` contains genuine insights—observations that would surprise someone unfamiliar with the domain.

**What to assess:**
- Does the reasoning contain non-obvious observations about the space?
- Would these insights be new information to someone outside the domain?
- Is there evidence of deep thinking that produces novel understanding?
- Does the founder reveal something about the problem that isn't immediately apparent?

**Signal strength:** High density of genuine insights scores higher than generic or obvious reasoning.

---

### Task 4.6: Connection Authenticity

**Purpose:** Evaluate whether the personal connection to the problem is genuine or manufactured—"I care about X because I experienced Y" versus "I care about X because it's a big market."

**What to assess:**
- Does the motivation feel authentic and personal?
- Is the connection rooted in genuine experience or market opportunity?
- Would this founder care about this problem regardless of its market size?
- Does the reasoning reveal intrinsic rather than extrinsic motivation?

**Signal strength:** Authentic, intrinsic motivation scores higher than market-driven opportunism.

---

## Dimension 5: Solution Elegance

These tasks evaluate whether the solution feels like the logical, inevitable answer with appropriate simplicity.

### Task 5.1: Conceptual Compression

**Purpose:** Evaluate whether the solution can be described simply, even if its implementation is complex—the best solutions can be captured in a sentence.

**What to assess:**
- Can the core solution be expressed in one clear sentence?
- Does understanding require extensive explanation or qualification?
- Is there a simple mental model for how this works?
- Does the solution have a "one-liner" that captures its essence?

**Signal strength:** Solutions expressible in simple terms score higher than those requiring lengthy explanation.

---

### Task 5.2: Mechanism Efficiency

**Purpose:** Evaluate whether the solution accomplishes its goal with minimal moving parts—each additional component is a potential point of failure.

**What to assess:**
- Does the solution avoid unnecessary complexity?
- Are there components that don't directly serve the core purpose?
- Could the same outcome be achieved more simply?
- Does every element of the solution earn its place?

**Signal strength:** Efficient, minimal solutions score higher than over-engineered complexity.

---

### Task 5.3: Natural Fit

**Purpose:** Evaluate whether the solution feels native to the problem space or imported from elsewhere—solutions that emerge from deep problem understanding feel natural.

**What to assess:**
- Does this solution feel like it belongs in this problem space?
- Is this a natural evolution of how practitioners think about the problem?
- Does it feel like a generic framework applied to a specific problem?
- Would domain experts find this approach intuitive?

**Signal strength:** Native, natural-feeling solutions score higher than imported or forced approaches.

---

### Task 5.4: User Model Alignment

**Purpose:** Evaluate whether the solution works the way its users think—solutions that match mental models feel inevitable; solutions that require users to think differently create friction.

**What to assess:**
- Does the solution fit existing user mental models?
- Would users immediately understand how to think about this solution?
- Does adoption require changing how users conceptualize the problem?
- Is the solution designed around user cognition or system requirements?

**Signal strength:** Solutions aligned with user mental models score higher than those requiring cognitive adjustment.

---

### Task 5.5: Obviousness in Hindsight

**Purpose:** Evaluate whether this solution, once encountered, makes you wonder why no one thought of it before—obvious in hindsight, non-obvious in foresight.

**What to assess:**
- Does this solution have the quality of being "obvious once you see it"?
- Would people slap their foreheads and say "of course!" upon hearing it?
- Is there a sense of inevitability once the solution is articulated?
- Does this feel like discovery of something that was always there?

**Signal strength:** Solutions with hindsight obviousness score higher than those that feel clever or forced.

---

## Holistic Evaluation Tasks

### Task 6.1: Holistic Problem-Solution Fit

**Purpose:** Provide an overall assessment of whether the problem and solution genuinely fit together, catching patterns or misalignments that individual tasks might miss.

**What to assess:**
- Taking everything together, does this feel like a genuine problem-solution fit?
- Is there coherence between the problem described and the solution offered?
- Does the founder's reasoning reinforce or undermine confidence in the fit?
- Would a reasonable evaluator believe this solution addresses this problem?

**Signal strength:** Overall coherence and fit across all dimensions.

---

### Task 6.2: Problem-Solution Drift Detection

**Purpose:** Detect whether the solution was designed for a different problem than the one being articulated—common in pivoted ideas or solution-seeking founders.

**What to assess:**
- Does the solution perfectly address the stated problem, or is there drift?
- Is there evidence that the solution came first and the problem was retrofitted?
- Does the `why_pick_idea` suggest the founder found a problem for their solution?
- Is there alignment or misalignment between the problem framing and solution design?

**Signal strength:** Tight alignment scores higher than evidence of drift or retrofitting.

---

### Task 6.3: Founder-Problem Authenticity

**Purpose:** Holistically assess whether this is the right founder for this problem—whether the combination of domain expertise, personal connection, and solution thinking suggests genuine fit.

**What to assess:**
- Is this a founder who should be solving this problem?
- Does the combination of inputs suggest authentic founder-problem fit?
- Would this founder have unique advantages in solving this problem?
- Is there evidence that the founder's background prepared them for this specific challenge?

**Signal strength:** Strong founder-problem fit scores higher than opportunistic or mismatched combinations.

---

## Summary

The problem-solution-fit-ranker function comprises **22 evaluation tasks** organized into six groups:

1. **Problem Reality** (4 tasks): Concrete Evidence, Specificity, Behavioral Evidence, Discovered vs. Invented
2. **Problem Intensity** (5 tasks): Frequency, Severity, Urgency, Coping Cost, Emotional Dimension
3. **Solution Directness** (4 tasks): Root Cause Targeting, Logical Inevitability, Mechanism Clarity, Scope Matching
4. **Founder Domain Expertise** (6 tasks): Experiential Evidence, Nuanced Understanding, Insider Language, Historical Awareness, Insight Density, Connection Authenticity
5. **Solution Elegance** (5 tasks): Conceptual Compression, Mechanism Efficiency, Natural Fit, User Model Alignment, Obviousness in Hindsight
6. **Holistic Evaluation** (3 tasks): Overall Fit, Drift Detection, Founder-Problem Authenticity

Each task produces a probability distribution across all input items, with higher scores indicating stronger performance on that dimension. The tasks collectively evaluate the fundamental question: Is there a real problem here, and does this solution actually solve it?
