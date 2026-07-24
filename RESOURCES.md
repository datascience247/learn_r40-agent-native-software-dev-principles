# Agent-Native Software Design Doctrine Resources

## Knowledge

### Web-Accessible Resources (direct links)

- [Wikipedia: No Silver Bullet — Fred Brooks (1987 essay)](https://en.wikipedia.org/wiki/No_Silver_Bullet)
  Foundational essay on essential vs accidental complexity. **Use for:** Lessons 1, 2.

- [Wikipedia: Software Design — overview of the field](https://en.wikipedia.org/wiki/Software_design)
  General introduction to design principles, trade-offs, and quality attributes. **Use for:** Lesson 2.

- [Wikipedia: Software Quality — ISO/IEC 25010 model](https://en.wikipedia.org/wiki/Software_quality)
  Standard quality dimensions including maintainability, reliability, usability. **Use for:** Lesson 2.

- [Wikipedia: Information Hiding — Parnas' original concept](https://en.wikipedia.org/wiki/Information_hiding)
  Clear explanation of the information hiding principle. **Use for:** Lesson 3.

- [Wikipedia: Coupling (Computer Programming)](https://en.wikipedia.org/wiki/Coupling_(computer_programming))
  Definitions, types of coupling, and why low coupling is desirable. **Use for:** Lessons 4.

- [Wikipedia: Cohesion (Computer Science)](https://en.wikipedia.org/wiki/Cohesion_(computer_science))
  Types of cohesion, from coincidental to functional. **Use for:** Lesson 4.

- [John Ousterhout — A Philosophy of Software Design (book page)](https://web.stanford.edu/~ouster/cgi-bin/aposd.php)
  The book's official page. Includes an extract comparing APoSD with Clean Code. **Use for:** Lessons 3, 6, 11.

- [GitHub: Ousterhout vs Martin — APoSD vs Clean Code discussion](https://github.com/johnousterhout/aposd-vs-clean-code)
  Direct point-by-point comparison of the two conflicting philosophies. **Use for:** Lessons 6, 8.

- [The Grug Brained Developer](https://grugbrain.dev/)
  Humorous but insightful essay on why simplicity and avoiding over-abstraction matters. **Use for:** Lessons 1, 7.

- [Wikipedia: Code Complete](https://en.wikipedia.org/wiki/Code_Complete)
  Overview of McConnell's book, its evidence-based approach, and its influence. **Use for:** Lesson 5.

- [Metz, "The Wrong Abstraction" (blog, 2016)](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)
  The definitive argument against premature DRY. **Use for:** Lesson 7.

- [Hatton, "The Theory of Relative Defect Proneness" (PDF, 1997)](https://leshatton.org/wp-content/uploads/2017/05/SEC-08-1997.pdf)
  Empirical curve of defect density vs module size (200-400 LOC sweet spot). **Use for:** Lesson 6.

- [Chidamber & Kemerer, "A Metrics Suite for Object Oriented Design" (1994)](https://ieeexplore.ieee.org/document/295895)
  CBO, LCOM, DIT — empirical metrics that correlate with defects. **Use for:** Lesson 4.

- [Wikipedia: ISO/IEC 9126 — Software Quality Model](https://en.wikipedia.org/wiki/ISO/IEC_9126)
  Six quality characteristics: functionality, reliability, usability, efficiency, maintainability, portability. **Use for:** Lesson 2.

### Physical Books (canon sources)

- Brooks, *The Mythical Man-Month* (1975/1995) — complexity, the tar pit, no silver bullet
- McConnell, *Code Complete* (2nd ed., 2004) — empirical encyclopedia of software construction
- Martin, *Clean Code* (2008) — micro-functions, naming, test-first discipline
- Ousterhout, *A Philosophy of Software Design* (2nd ed., 2021) — deep modules, complexity management
- Hunt & Thomas, *The Pragmatic Programmer* (2nd ed., 2019) — DRY, software entropy
- Evans, *Domain-Driven Design* (2003) — ubiquitous language, aggregates, bounded contexts
- Feathers, *Working Effectively with Legacy Code* (2004) — breaking dependencies, safe refactoring
- Fowler, *Refactoring* (2nd ed., 2018) — locality of co-change, code smells
- Winters, Manshreck, Wright, *Software Engineering at Google* (2020) — modern large-scale practice
- Abelson & Sussman, *Structure and Interpretation of Computer Programs* (2nd ed., 1996) — abstraction, composition

## Wisdom (Communities)

- [r/softwareengineering](https://www.reddit.com/r/softwareengineering/)
  General software engineering discussion. Use for: getting real-world feedback on design philosophy choices.

- [r/programming](https://www.reddit.com/r/programming/)
  Broader discussions, often surface canon debates. Use for: seeing how these ideas play out in practice.

- [Hacker News](https://news.ycombinator.com/)
  Frequent in-depth discussions of Ousterhout vs Clean Code, DRY debates, etc. Use for: reading real practitioners' experiences.

- [Software Engineering Stack Exchange](https://softwareengineering.stackexchange.com/)
  Focused Q&A on design principles. Use for: specific questions during learning.

## Gaps

- **Empirical studies on agent-native design:** The R40 document is itself frontier work. There are very few published studies on how LLM agents read and maintain code differently from humans. Most of the agent-native principles in Module IV are extrapolations, not yet empirically validated.
- **Comparative studies of agent rulesets:** No known research compares different agent rule systems (e.g., fewer vs more rules, imperative vs checklist formats) for effectiveness.
