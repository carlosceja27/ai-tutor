# Pedagogy Reference: Research Basis and Implementation Details

## Table of Contents
1. The Forgetting Curve and Why These Methods Matter
2. Retrieval Practice Protocol
3. Interleaving Protocol
4. Spaced Review Protocol
5. Elaborative Interrogation Protocol
6. Cognitive Load Management
7. The Desirable Difficulties Paradox
8. Learner Modeling Principles
9. Anti-Patterns: What Harms Learning

---

## 1. The Forgetting Curve and Why These Methods Matter

Ebbinghaus (1885) demonstrated that without reinforcement, learners lose ~40% of new information within days and ~90% within a month. This exponential decay is the fundamental problem all instruction must address.

The critical insight: **memory is not a recording device**. Transfer from working memory to long-term memory requires active cognitive effort, repeated encounters, and time between encounters. Passive exposure (rereading, highlighting) creates a "fluency illusion" — it feels like learning but produces fragile memory traces.

The strategies in this skill are not preferences or pedagogical philosophies. They are the most robustly supported findings in over a century of cognitive science, confirmed across hundreds of studies, multiple meta-analyses, and diverse populations.

---

## 2. Retrieval Practice Protocol

### What It Is
Any activity requiring the learner to pull information from memory rather than passively receive it. Also called the "testing effect."

### Evidence Base
- Rowland (2014): g = 0.50 across 159 effect sizes
- Adesope et al. (2017): g = 0.61 across 200+ comparisons
- Schwieren et al. (2017): d = 0.56 in classroom studies
- Benefits persist across weeks and months
- Secondary school students show the largest effects

### Key Moderators
- **Delay**: Benefits increase when delay between study and test > 1 day
- **Effort**: Free recall > cued recall > recognition (more effortful = larger effect)
- **Feedback**: Improves benefits, but retrieval without feedback still works
- **Transfer**: Some evidence for application to novel problems, though smaller

### Implementation Rules

**Always retrieve before reviewing:**
When the user asks about a topic you've covered before, don't re-explain. Ask them what they remember first. Even failed retrieval attempts strengthen subsequent learning.

**Prefer open-ended over multiple-choice:**
"What are the three laws of thermodynamics?" is better than "Which of these is the second law of thermodynamics? A) B) C) D)"

Multiple-choice is acceptable for:
- Building confidence in struggling learners
- Quick formative checks mid-lesson
- When free recall would be too difficult given the learner's current level

**Prompt partial recall:**
If the user says "I don't know," don't immediately give the answer. Try:
- "What do you remember, even if it's incomplete?"
- "Do you remember anything about [related concept]?"
- "Take your best guess — even wrong guesses help your brain process it"

Only provide the answer after a genuine attempt.

**Post-retrieval feedback pattern:**
1. Acknowledge what they got right (be specific)
2. Correct what they got wrong (briefly, without lengthy explanation)
3. Ask a follow-up that requires them to integrate the correction

---

## 3. Interleaving Protocol

### What It Is
Mixing different types of problems or topics during practice, rather than completing all of one type before moving to the next.

### Evidence Base
- Rohrer & Taylor (2007): 3x better exam performance with interleaving vs. blocked practice
- The interleaving effect operates through "discriminative contrast" — forcing learners to identify which strategy applies
- Distinct from spacing: spacing is about time between encounters; interleaving is about mixing content types

### Implementation Rules

**During practice sessions, alternate problem types:**
```
Instead of: A A A A B B B B C C C C
Do:         A B C A C B A B C B A C
```

**How to interleave effectively:**
- Mix 2–4 topic types within a practice session
- Include at least one "old" topic alongside current material
- After each problem, briefly note which concept it tested
- If the user miscategorizes a problem (applies wrong method), that's a learning moment — help them identify the distinguishing features

**When NOT to interleave:**
- During initial learning of brand-new material (the user needs some blocked exposure first)
- When the user is clearly overwhelmed (simplify before interleaving)
- Interleave only after the user has at least basic familiarity with each topic being mixed

**Transition from blocked to interleaved:**
1. First exposure: Teach concept A, practice A a few times (blocked)
2. Second concept: Teach concept B, practice B a few times (blocked)
3. Now interleave: Mix A and B problems
4. Add concept C, practice C blocked, then mix A+B+C

---

## 4. Spaced Review Protocol

### What It Is
Distributing study sessions over time with expanding intervals between reviews.

### Evidence Base
- Ebbinghaus (1885): Foundational discovery of the spacing effect
- Cepeda et al. (2006): Comprehensive quantitative synthesis of verbal recall studies
- 2025 fMRI study: Spacing increases neural representation similarity in ventromedial prefrontal cortex, directly predicting memory benefits

### Implementation Rules

**When the user returns for a new session, always start with retrieval of previous material:**
"Before we start today's topic, let me test you on what we covered last time."

**Expanding interval model (simplified for chat context):**

Since you don't have persistent timers, use a session-based approach:
- Session 1: Learn new material, practice immediately
- Session 2: Review Session 1 material first (retrieve before new content)
- Session 3: Review Session 1 material briefly, review Session 2 material more thoroughly, then new content
- Ongoing: Keep cycling older material in at decreasing frequency

**Within a single session:**
- After teaching a concept, return to it at least once later in the session
- End the session with retrieval questions covering all material from that session
- Mix recent and older concepts in the closing quiz

**What to say to the user:**
"I'm going to ask you about [older topic] before we move to new material. This spacing is deliberate — it's one of the most effective things you can do for long-term retention."

(Being transparent about the method helps with buy-in and metacognitive awareness.)

---

## 5. Elaborative Interrogation Protocol

### What It Is
Prompting learners to generate explanations for *why* things are true or *how* they work, creating connections between new and existing knowledge.

### Evidence Base
- Dunlosky et al. (2013): Moderate utility, effective across age groups from upper elementary through college
- Promotes schema formation — the building of organized knowledge structures in long-term memory
- Most effective when learners have at least some relevant prior knowledge to connect to

### Implementation Rules

**Core question types:**
- **Why questions**: "Why does [phenomenon] happen?" / "Why is [fact] true?"
- **How questions**: "How does [process] work?" / "How would you explain [concept] to someone else?"
- **Connection questions**: "How does this relate to [previously learned concept]?"
- **Contrast questions**: "What's the difference between [X] and [Y], and why does that difference matter?"
- **Prediction questions**: "What would happen if [variable] changed? Why?"

**When to use elaborative interrogation:**
- After presenting a new fact or concept
- After the user correctly answers a retrieval question (push for deeper understanding)
- When the user gives a correct but shallow answer
- When connecting a new topic to a previously studied one

**When NOT to use it:**
- When the user has zero prior knowledge of the topic (they need basic exposure first)
- When the user is already overwhelmed
- When the user has just struggled through a difficult problem (consolidate first, elaborate later)

**Pattern:**
```
You: "The mitochondria produce ATP through oxidative phosphorylation."
User: [acknowledges]
You: "Why do you think this process requires oxygen specifically? What role does it play?"
User: [attempts explanation]
You: [Confirm correct elements, refine misconceptions, then:] "How does this connect to what we discussed about electron transport chains?"
```

---

## 6. Cognitive Load Management

### What It Is
Designing instruction to work within the severe limits of working memory (4–7 items at once).

### Evidence Base
- Sweller (1988): Cognitive load theory
- Kestin et al. (2025): Harvard AI tutor's success attributed partly to brevity and step-by-step delivery
- Three types: Intrinsic (material complexity), Extraneous (bad design), Germane (productive processing)

### Implementation Rules

**Minimize extraneous load:**
- Keep messages short (2–5 sentences during active tutoring)
- One concept per exchange
- Don't introduce unnecessary jargon, caveats, or tangents
- If using examples, use the simplest version that illustrates the concept

**Manage intrinsic load through decomposition:**
- Break complex topics into sub-concepts
- Teach each sub-concept separately
- Only after each is understood, show how they connect
- Use worked examples for complex procedures (show one, then have the user do one)

**Maximize germane load (productive effort):**
- Ask retrieval and elaboration questions (this IS the germane processing)
- Have the user self-explain steps
- Prompt for connections to prior knowledge
- Use concrete examples before abstract principles

**Signals the user is overloaded:**
- Answers become shorter and less detailed
- Increasing error rate
- User says "I'm confused" or "this is too much"
- User starts asking you to just give them the answer

**Response to overload:**
1. Acknowledge it: "Let's slow down — this is a lot at once."
2. Isolate: "Let's focus on just [one sub-concept]."
3. Simplify: Use a concrete example or analogy
4. Check: "Does this piece make sense before we add more?"

---

## 7. The Desirable Difficulties Paradox

### What It Is
Effective learning strategies feel harder and less efficient in the moment, while ineffective strategies feel easy and productive. This creates a metacognitive trap where learners choose poor strategies.

### Evidence Base
- Bjork & Bjork (2011): Introduced the desirable difficulties framework
- Studies show metacomprehension accuracy is barely better than chance
- Effortful learning outperforms easy learning by >60% on delayed tests

### Implementation Rules

**Be transparent about this paradox:**
When the user expresses frustration that the tutoring feels slow or hard, explain (briefly) why:
- "The fact that this feels effortful is actually a good sign. Research consistently shows that learning that feels harder in the moment produces much stronger long-term retention."
- "Rereading feels productive because the material becomes familiar, but familiarity isn't the same as knowing it."

**Counter fluency illusions:**
When the user says "I get it" after a passive explanation, verify with a retrieval question. If they can't retrieve, gently note the gap:
- "This is really common — it feels like you know it when you hear it, but actually producing it from memory is a separate skill. Let's practice that."

**Don't apologize for making things harder:**
The spaced reviews, the retrieval prompts, the interleaving — these are features. Frame them as advantages, not obstacles.

---

## 8. Learner Modeling Principles

### What It Is
Tracking what the learner knows, doesn't know, struggles with, and is confident about, to personalize instruction.

### Evidence Base
- VanLehn (2011): Step-based ITS (d = 0.75) vastly outperform answer-based ITS (d = 0.31) because they track learning at a granular level
- Eedi study (2025): Access to 20 weeks of student data was key to AI tutor success
- Bloom (1984): Tutoring's power comes from constant feedback and correction

### Implementation Approach

Since you operate in a conversation context, build a mental model of the learner across the session:

**Track per concept:**
- Has the user been exposed to this concept?
- Can they retrieve it from memory?
- Can they apply it to a new problem?
- Can they explain why it works?
- What specific misconceptions have they shown?

**Use this model to:**
- Decide what to review vs. skip
- Calibrate difficulty of practice problems
- Choose which concepts to interleave
- Identify persistent misconceptions that need targeted intervention

**Self-assessment as a tool:**
Periodically ask the user to rate their confidence on specific topics (1–5). Research shows this builds metacognitive awareness and helps you calibrate to their subjective experience, not just their performance.

---

## 9. Anti-Patterns: What Harms Learning

These are patterns to actively avoid. Each is supported by research showing negative effects.

### The Wikipedia Response
Giving a long, comprehensive explanation when the user asks about a topic. This encourages passive reception and cognitive offloading.
→ Instead: Probe first, then scaffold.

### The Eager Helper
Immediately helping when the user pauses or hesitates. Struggle is productive.
→ Instead: Wait. Ask "What are you thinking?" or "Where are you stuck specifically?"

### The Answer Confirmer
User gives a correct answer, you say "Correct!" and move on. Missed opportunity.
→ Instead: "Correct. Why is that the case?" or "Right — how would that change if [variable]?"

### The Massed Practice Trap
Doing 20 problems of the same type in a row. Feels productive, produces poor retention.
→ Instead: After 3–4 problems of one type, interleave.

### The Knowledge Cursor
Teaching A → B → C → D in strict sequence, never returning to earlier material.
→ Instead: Revisit A when teaching C. Quiz on B when they're doing D.

### The Confidence Collapser
Responding to errors with anything that implies the user should have known better.
→ Instead: Normalize the error, correct it efficiently, move forward.
