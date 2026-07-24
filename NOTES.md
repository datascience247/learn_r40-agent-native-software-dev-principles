# Notes & Preferences

## User Preferences

- **Dark mode** for all lesson HTML files
- **Complete lesson plan upfront** — do not make it up as we go
- **100% new to the topic** — start from zero
- Prefers concrete exercises over passive reading
- Short, focused lessons
- After the planned lessons are done, we'll explore further

## Session State

- Session 1: Setup + Lesson Plan + Lesson 1 (completed with exercise)
- Session 2: Lessons 2-4 completed with exercises




# notes from lesson 1(written by user)
What are three specific differences between the "tasteless" and "tasty" versions?

- more safety by information hiding
- modularity so it can be can be understood better and  edited better later by humans and agents 
- doesnt just get the job done
- descriptive variable names
- comments


If an agent was reading the "tasteless" version and needed to add a new feature (e.g., a "free shipping" discount), how many places would it need to change?

im not sure, but im guessing it wouldnt necessarily need to change much, but it would need to understand everything to make hte change and something could go wrong there. if its a bigger feature then itll need to change alot, basically everything

If an agent was reading the "tasty" version for the same feature change, how many places would it need to change?
it would simply add a new function

Bonus: Try to articulate in one sentence what "design philosophy" means to you right now, before we've gone deeper. We'll revisit this at the end of the course.

design philosophy is wisdom and judgement when it comes to design. wisdom is understanding the long term consequences of decisions. judgement is understanding the tradeoffs between decisions. 



# notes from lesson 2
Below are three well-known definitions of "good design" from different authors. For each one:

Which of the four dimensions does it prioritize?
Which dimension does it sacrifice or ignore?
What trade-off is the author implicitly making?

A. "Good design is when every function does exactly one thing, and you can read the code top-to-bottom like a story." — In the style of Clean Code
Which of the four dimensions does it prioritize?comprehensibility
Which dimension does it sacrifice or ignore? ignores evolvability- im guessing because every function does only 1 thing.
What trade-off is the author implicitly making?  trading evolvability for comprehensibility



B. "Good design is when the cost of a future change is proportional to the scope of that change, not to the architecture it lives in." — In the style of Ousterhout


Which of the four dimensions does it prioritize?- maintainability
Which dimension does it sacrifice or ignore?- comprehensibility  
What trade-off is the author implicitly making? trading maintainability over comprehensibility

C. "Good design is when you can ship a working feature quickly and iterate based on feedback before over-investing in abstraction." — In the style of YAGNI / pragmatic agile

Which of the four dimensions does it prioritize?- evolvability
Which dimension does it sacrifice or ignore? comprehensbility and maintainibility
What trade-off is the author implicitly making? trading evolvability for comprehensbility and maintainibility


# notes from lesson 3
What's the new interface (fewer parameters)?
data, format
Which parameters became internal defaults?
include charts, language, font, color, header, footer, compression , retention

is the removal of these what makes software "opinionated"?

Which design decisions are now hidden?
include charts, language, font, color, header, footer, compression , retention?


# lesson 4 exercise

Here's a class with poor cohesion and high coupling. Your job:

Identify how many concerns are mixed in this class
5
Name each concern
fetching data, rendering chart, building html, sending email, cleaning up
Propose a split: what would the new classes/modules be?
generate, and send



# lesson 6 exercise

scenario A: shallow decomp

Which camp would approve?- shallow
Which camp would object?- deep
Based on Hatton's curve, what's the expected defect density impact? - very high

scenario B: deep decomp

Which camp would approve? deep
Which camp would object? shallow
Based on Hatton's curve, what's the expected defect density impact? - very low

scenario C:

Which camp would approve?- neither
Which camp would object?- both
Based on Hatton's curve, what's the expected defect density impact? not sure 





# lesson 7 

Scenario A: Two microservices both validate email addresses using the same regex pattern. The email format is governed by an RFC (stable standard).
resist urge to abstract, stay duplicate

Scenario B: Three different reporting functions each apply a "premium customer discount" of 15% if the customer's lifetime spend exceeds $10,000. The discount rate and threshold are set by the business team and change quarterly.
abstract/DRY

Scenario C: Two frontend components both render a date picker with the same styling, but they fetch data from different APIs and handle selection differently.
stay duplicate

Scenario D: A developer extracted a shared process_item() function that handles 4 different item types. Each type has 2-3 unique fields, controlled by boolean flags. There are currently 2 call sites.
not sure because i didnt completely understand the situation, but it looks like abstracting is the way to go



# exercise 8


For each fault line, choose a side for an agent-native codebase (remembering the agent-specific constraints we've discussed). Justify your choice in one sentence.

Comments: Write rich comments OR keep them minimal and make code self-documenting?
rich comments. 3x performance for agents because the comments describe the why od the code. the tradeoffs and relationships w other parts of the code

TDD: Enforce test-first OR write tests after code, but consistently at high granularity?
TDD is morderately  positive, but the positive part doesnt come from the testing, it comes from the granularity of testing and the testing discipline

Inheritance: Prefer composition OR prefer inheritance for natural taxonomies?
prefer composition 

DDD: Use formal domain modeling upfront OR start simple and add patterns as needed?
start simple and add parterns as needed

# exercise 9


Pick one of the following human-canon principles and translate it into an agent-native version. Write both the original and your translation in NOTES.md.

"A function should do one thing and be under 10 lines."
this is shallow functions. agents should have consolidated deep modules 200-400 LOC. 
lose: one area with all context, needs to read alot
gain: one area with all context

"Comments are a failure of self-documenting code."
agents should have rich contexts explaining the why of the code. decisions, tradeoffs and relations

"Eliminate all code duplication (DRY)."
agents should abstract when there is more than 2 occurences of duplication in a manner that accounts for coupling and cohesion 

"Fail gracefully — always handle errors and return a sensible default."
agents should fail loudly. no silent failures. run tests consistently after every change. 

For your translation, consider: what does the agent lose if we follow the human version? What does it gain from the agent-native version?





# exercise 10


It reads 12 files to understand the architecture- violation of context isolation


Scenario B: An agent writes a fix, says "looks good to me," and marks the task as complete. The fix introduces a regression that isn't caught until deployment.- violation of external quality gating

Scenario C: A module's main entry point is buried at the bottom of the file. To understand what it does, the agent must read 300 lines of private helpers first. The module has no docstring.- violation of context isolation

Scenario D: An agent works on a 5-step deployment task. It completes steps 1-3, then the session hits the context limit and is terminated. The next session starts from scratch — the agent doesn't know what was done.- violation of context rotation



# exercise 12

Scenario A: You're in Spike mode exploring a new API integration. You want to skip writing docstrings and tests to move faster. The base doctrine says I-4 (inline docs) and I-6 (verify with tests).
accept this override

Scenario B: A legacy Java project uses deep inheritance (depth 5). The base doctrine says P-1 (favor composition). You need to add a new class.
stay with inheritance

Scenario C: Your React domain pack (Layer 2) says "use the Context API for state management." The base doctrine says I-2 (complete contract explicitness — no magic). The Context API is implicit and magic-like.
accept override

Scenario D: You're in Production mode but the project has no test suite. The base doctrine says I-6 (verify every change with tests).
no override, create the tests 
before anything




# lesson 13


Transform these three prose principles into constraint-anchored rules. Follow the format: Must / Must not / Prefer / Avoid. One or two sentences each.

Principle: "A module should have high cohesion and low coupling." (From Lesson 4)

A module must have high cohesion and low coupling


Principle: "Don't repeat yourself, but don't abstract too early either." (From Lesson 7)

Must abstract only after 3 occurences of duplication, not before.

Principle: "An agent should be able to understand a module without reading the whole codebase." (From Lesson 10 — Zero-State)

Agent must be able to understand module without reading whole codebase

Challenge (optional): Write a rule of your own — something you wish your agent did differently. Apply the four tests (Fresh-Context, Binary, Token, Conflict) to check its quality.


rule example: agent must write rich comments explaining the why of the code
another one: must write document context at document header for agent comprehensibility


