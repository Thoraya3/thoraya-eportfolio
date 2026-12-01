# Intelligent Agents – Unit 3 Reflection

## Agent Architectures

---

## What? (Description)

Unit 3 focused on agent architectures and the different approaches that can be used to design intelligent agents.

The unit developed my understanding of what happens inside an agent. An agent can be viewed as a software program operating within an architecture, receiving information from its environment and selecting actions intended to achieve its objectives.

The main agent architecture approaches introduced in this unit were:

- Symbolic reasoning agents
- Reactive agents
- Hybrid agents

The unit also introduced agents with internal state, deductive reasoning, practical reasoning, Belief–Desire–Intention (BDI) agents, subsumption architecture and emergent behaviour.

---

## Symbolic Reasoning Agents

Symbolic reasoning is one of the classical approaches to intelligent-agent design.

A symbolic or deliberative agent maintains an explicit symbolic representation of its environment and uses reasoning to determine which actions should be performed.

In simplified form:

`Observe → Represent → Reason → Decide → Act`

Symbolic architectures can be useful when an agent requires explicit knowledge representation, logical reasoning and planning.

However, the lecture introduced two important challenges.

### Transduction Problem

The transduction problem concerns the difficulty of translating a complex real-world environment into an accurate symbolic representation quickly enough for that representation to remain useful.

Real environments may include changing information, uncertainty, visual information and other complexities that are difficult to represent completely through symbols.

### Symbolic Representation and Reasoning

A second challenge concerns efficiently representing and manipulating symbolic information.

As the amount of knowledge and the number of possible actions increase, the reasoning and search processes required to select an action may become computationally expensive.

This helped me recognise that an architecture with sophisticated reasoning may not always be appropriate when an agent needs to respond rapidly to environmental changes.

---

## Deductive Reasoning

The unit also explored deductive reasoning and theorem proving.

The basic principle is that knowledge about the environment and rules governing appropriate actions can be represented logically.

An agent can then use reasoning to determine which action follows from its current knowledge.

This connects directly with the First-Order Logic material from Unit 2.

Unit 2 introduced formal representations of objects, relationships and rules, while Unit 3 demonstrated how these representations can contribute to agent decision-making.

---

## Agents with State

An agent does not necessarily make decisions based only on its immediate observation.

An agent can maintain an **internal state** containing information about its environment and previous observations.

The interaction can be simplified as:

`Environment → See → Percept → Update State → Select Action → Environment`

The agent observes its environment and generates a percept. The percept updates the agent's internal state, and the action-selection mechanism uses that updated state to determine an appropriate action.

The selected action affects the environment and the cycle repeats.

This forms the basis of an **agent control loop**.

Maintaining internal state therefore enables an agent to make decisions using both current observations and information retained from previous interactions.

---

## Agent Control Loop

A simplified agent control loop consists of:

1. The agent begins with an initial internal state.
2. The agent observes the environment.
3. The observation generates a percept.
4. The internal state is updated using the percept.
5. The agent selects an action according to the updated state.
6. The action is performed.
7. The agent observes the environment again.
8. The process repeats.

This continuous cycle demonstrates how intelligent agents interact dynamically with their environments.

---

## Practical Reasoning

Another important concept introduced in Unit 3 was **practical reasoning**.

Practical reasoning concerns determining what an agent should do in a particular situation.

The unit distinguished two important stages:

### Deliberation

Deliberation determines **what objective should be achieved**.

The output of deliberation is an intention.

### Means-End Reasoning

Means-end reasoning determines **how the selected objective can be achieved**.

The output is a plan containing actions that move the agent from its current situation towards its intended goal.

This distinction helped me understand the relationship between objectives, intentions, planning and actions.

---

## Belief–Desire–Intention (BDI) Architecture

The unit introduced the Belief–Desire–Intention model as an important architecture for practical reasoning.

### Beliefs

Beliefs represent information the agent currently holds about itself, its environment and the state of the world.

### Desires

Desires represent objectives or states that the agent might wish to achieve.

An agent may have multiple and potentially competing desires.

### Intentions

Intentions represent goals to which the agent has committed.

The key distinction between desires and intentions is therefore **commitment**.

A desire is a potential objective, whereas an intention is an objective the agent has selected and committed to pursuing.

This distinction is particularly important because an agent may have many possible desires but should select a consistent set of intentions to guide its subsequent actions.

---

## Planning and Block World

The lecture used Block World as an example of planning and symbolic representation.

The environment contains blocks that can be manipulated by a robot arm.

The environment can be represented using predicates such as:

`On(x,y)` – object x is on top of object y.

`OnTable(x)` – object x is on the table.

`Clear(x)` – nothing is on top of object x.

`Holding(x)` – the robot arm is holding object x.

Possible actions include:

- `Stack(x,y)`
- `Pickup(x)`
- `UnStack(x,y)`
- `PutDown(x)`

A goal can be represented as a collection of logical conditions that must become true.

A plan is then a sequence of appropriate actions that transforms the current state into the required goal state.

This example demonstrated the relationship between knowledge representation, goals, actions, preconditions and planning.

---

## Reactive Architectures

Reactive architectures developed partly in response to limitations associated with symbolic reasoning.

Instead of requiring a detailed symbolic model of the environment and extensive reasoning before every action, reactive agents respond more directly to environmental conditions.

A simplified representation is:

`Perception → Behaviour/Rule → Action`

Reactive architectures can therefore be useful in dynamic environments where rapid responses are important.

However, reduced reliance on explicit symbolic reasoning may make complex long-term planning more difficult.

---

## Subsumption Architecture

The unit introduced Rodney Brooks' subsumption architecture as an important example of a reactive architecture.

Subsumption architecture organises simple behaviours into layers.

Lower-level behaviours can represent fundamental activities such as:

- Avoiding obstacles
- Maintaining movement
- Responding to immediate environmental conditions

Higher layers can represent more complex behaviours.

An important advantage of this layered architecture is that individual behaviours can be designed, tested and debugged separately.

Complex overall behaviour can then emerge from interactions between relatively simple behavioural components and their environment.

---

## Emergent Behaviour

Emergent behaviour occurs when the overall behaviour demonstrated by an agent or collection of agents becomes more complex than the individual rules explicitly programmed into each component.

In simplified form:

`Simple Rules + Interaction + Environment → Complex Observed Behaviour`

The lecture used examples such as coordinated movement to demonstrate how relatively simple local behaviours can collectively produce more sophisticated patterns.

This concept is important because observed behaviour may not always map directly to a single explicitly programmed rule.

Emergence can produce powerful adaptive behaviour, but it may also create challenges when developers need to predict, explain or control complex agent behaviour.

---

## Hybrid Agent Architectures

Hybrid architectures attempt to combine the strengths of symbolic and reactive approaches.

A hybrid agent can use deliberative reasoning for planning and longer-term objectives while retaining reactive mechanisms for situations requiring an immediate response.

In simplified form:

`Planning and Reasoning + Rapid Reactive Behaviour = Hybrid Architecture`

This approach can be useful where an agent requires both longer-term decision-making and rapid responses to unexpected environmental changes.

The key lesson from comparing the architectures is that there is no single architecture that is ideal for every intelligent-agent problem.

Architecture selection should consider:

- Complexity of the task
- Required response time
- Environmental uncertainty
- Planning requirements
- Available information
- Computational resources
- Safety and operational risk

---

# Collaborative Discussion 1 – Summary Post

## Summary Post

Over the first three units, my understanding of agent-based systems has developed from viewing agents primarily as autonomous software towards recognising the importance of architecture, reasoning and appropriate control. The growth of agent-based systems has been supported by increasing connectivity, ubiquitous computing, greater artificial intelligence capabilities and the growing delegation of tasks to software. These developments create environments where systems need to react to change while continuing to pursue organisational objectives (Wooldridge, 2009).

My initial post focused particularly on the organisational benefits of agents, including reduced human intervention, distributed decision-making and the ability to respond dynamically to changing conditions. Engaging with my peers' contributions developed this perspective further, particularly around the risks associated with autonomous decision-making. I therefore consider controlled, risk-based autonomy particularly important. Low-risk and reversible decisions may be suitable for autonomous execution, whereas actions with significant operational, financial, security or safety consequences should involve human review. Appropriate controls can include authority limits, activity logging, escalation rules and rollback mechanisms (Parasuraman, Sheridan and Wickens, 2000).

Unit 2 introduced First-Order Logic and demonstrated how formal representations of objects, relationships and rules can support knowledge representation and reasoning. Unit 3 extended this understanding by introducing symbolic, reactive and hybrid agent architectures. Symbolic approaches provide explicit reasoning capabilities, while reactive approaches prioritise rapid responses to environmental changes. Hybrid architectures can combine these strengths, demonstrating that there is no single architecture suitable for every problem (Wooldridge and Jennings, 1995).

The BDI model also clarified the distinction between desires and intentions: desires represent possible objectives, while intentions represent objectives to which an agent has committed. Overall, I now understand that effective agent design requires not simply greater autonomy, but an appropriate combination of reasoning, responsiveness, architecture and human oversight.

---

## So What? (Interpretation)

Unit 3 changed my understanding of intelligent agents because I now recognise that defining an agent's objective is only one part of agent design.

The internal architecture determines how an agent represents information, reasons about its environment, responds to changes and selects actions.

I found the comparison between symbolic and reactive architectures particularly useful.

Symbolic agents provide explicit reasoning and planning, which can be useful where decisions need to follow structured knowledge or rules. However, this reasoning introduces complexity and may not always provide sufficiently rapid responses in highly dynamic environments.

Reactive architectures prioritise direct responses to environmental changes. This supports rapid and adaptable behaviour, although complex long-term planning may be more difficult.

Hybrid architectures are therefore particularly interesting because they attempt to combine both capabilities.

This has a practical connection with my professional experience in application programming and automation.

In enterprise automation, some decisions are based on clearly defined business rules and structured workflows. However, systems must also react to operational events, exceptions and changing conditions.

An intelligent solution may therefore require different mechanisms for different types of decisions.

For example, an enterprise agent could use planning and reasoning to determine how to complete a multi-step service request while retaining reactive mechanisms for security alerts, system failures or other events requiring immediate escalation.

The BDI model also provided a useful way of thinking about agent decision-making.

The distinction between desires and intentions helped me understand that an agent may identify multiple possible objectives but should commit to goals that are achievable and consistent with its existing commitments.

This is particularly relevant when designing agents that need to prioritise competing business objectives.

---

# Development Team Project – Group A

## Project

**Design Proposal: An LLM-Powered Multi-Agent Research Assistant**

### Project Overview

As part of Group A, I contributed to the design proposal for an LLM-powered multi-agent research assistant for postgraduate researchers in computing and engineering.

The final proposed system used four cooperating agents:

- **Planner** – decomposes the research topic into sub-questions and coordinates the workflow.
- **Retriever** – searches academic sources for relevant papers.
- **Processor** – removes duplicates, ranks papers and generates summaries.
- **Storage** – saves the processed research output.

The final team report proposed a user-approved research plan, bounded replanning when results are insufficient, source-linked summaries, and Markdown and JSON outputs.

### My Contribution

My responsibility within the four-member Group A team was **Part 2 – Requirements, Assumptions and Tools**, which became **Section 3** of the final team report.

My contribution included:

- Defining functional requirements for the research agent.
- Defining non-functional requirements, including resilience, traceability and resource constraints.
- Documenting the assumptions under which the proposed system would operate.
- Evaluating and selecting appropriate tools, models, APIs and development environments.
- Comparing selected technologies with rejected alternatives.
- Supporting requirements and technology choices using intelligent-agent literature.

The final design used:

- **Python** for transparent agent implementation.
- **Groq-hosted Llama 3.3 70B** for planning and summarisation.
- **Ollama** as a local LLM fallback.
- **arXiv API** as the primary academic retrieval source.
- **Semantic Scholar** as a secondary retrieval source.
- **sentence-transformers (all-MiniLM-L6-v2)** for semantic ranking.
- **JSON and Markdown** for structured and human-readable outputs.
- **pytest, VS Code, venv and GitHub** for development, testing and collaboration.

The final submitted report incorporated these requirements and technology choices into the wider Planner, Retriever, Processor and Storage architecture.

### Reflection on My Contribution

The team project strengthened my understanding of how requirements influence the technical design of an intelligent-agent solution.

I learned that technology selection should not depend only on whether a tool provides the required functionality. Transparency, resilience, resource constraints, traceability and characteristics of the operating environment are also important.

The technology-comparison activity demonstrated that selecting a tool involves trade-offs. For example, plain Python provides greater visibility into agent logic and coordination, while higher-level frameworks may hide some implementation details. Similarly, semantic ranking provides capabilities beyond simple keyword matching when comparing research questions with papers.

Working within a four-member team also demonstrated the importance of consistency between individual contributions. My requirements, assumptions and technology choices needed to align with the shared Planner, Retriever, Processor and Storage architecture.

This experience highlighted the importance of clearly defined responsibilities, assumptions and interfaces when designing a multi-agent system collaboratively.

### Teamwork Evidence

Evidence of my individual contribution includes:

- Final Group A Development Team Project Report
- My contribution to **Section 3 – Requirements, Assumptions and Tools**
- Functional requirements
- Non-functional requirements
- System assumptions
- Tools, models and API evaluation
- Comparison of selected and rejected technologies
- Integration of my contribution into the final four-agent design

---

## What Next? (Action)

Following Unit 3 and the completion of the Development Team Project, I want to develop a stronger understanding of how the proposed architecture can move from design into implementation.

I will continue to evaluate agent architectures according to:

- Type of environment
- Amount of uncertainty
- Required response speed
- Need for long-term planning
- Available knowledge
- Computational complexity
- Consequences of incorrect actions
- Required level of human oversight

The submitted team proposal gives me a practical architecture that I can use when considering later implementation activities.

In particular, I want to explore how the following elements can be implemented and tested:

- LLM-supported planning and task decomposition
- Agent coordination
- Internal state and memory
- Semantic retrieval and ranking
- Tool interaction
- Human approval
- Exception and API failure handling
- Bounded replanning
- Source-linked summarisation
- Structured output storage

I will continue recording implementation activities, testing evidence, technical decisions and reflections in my e-Portfolio as the module progresses.

---

## Unit 3 Learning Summary

The main concepts I learned in Unit 3 are:

1. An agent architecture defines how the agent's components support perception, reasoning and action.
2. Symbolic agents use explicit representations and reasoning to determine appropriate actions.
3. Symbolic reasoning can face challenges when translating complex real-world environments into useful symbolic representations.
4. Agents can maintain internal state to preserve information from previous perceptions.
5. An agent control loop continuously connects perception, state updates, action selection and environmental interaction.
6. Practical reasoning involves deciding both what should be achieved and how it should be achieved.
7. BDI architectures represent beliefs, desires and intentions.
8. A desire represents a possible objective, while an intention represents an objective to which the agent has committed.
9. Reactive architectures prioritise direct responses to environmental conditions.
10. Subsumption architecture organises simple behaviours into layers.
11. Emergent behaviour can arise from interactions between simple rules, agents and their environment.
12. Hybrid architectures attempt to combine deliberative reasoning with reactive behaviour.
13. Architecture selection should depend on the characteristics and requirements of the problem.
14. System requirements influence technology and architecture decisions.
15. Technology selection requires evaluating trade-offs rather than simply selecting available tools.
16. Multi-agent development requires clear responsibilities, assumptions and interfaces between components and team members.

---

## Collaborative Discussion 1 – Completion

The three-stage Collaborative Discussion 1 is now complete:

- [x] Unit 1 – Initial Post
- [x] Unit 2 – Peer Response 1
- [x] Unit 2 – Peer Response 2
- [x] Unit 3 – Summary Post

The discussion developed my understanding of the motivations for agent-based computing, organisational benefits, autonomy, operational risk, human oversight and the importance of selecting appropriate agent architectures.

---

## Unit 3 Evidence

- [x] Unit 3 overview reviewed
- [x] Agent Architecture lecturecast reviewed
- [x] Symbolic reasoning agents studied
- [x] Deductive reasoning reviewed
- [x] Agents with internal state reviewed
- [x] Agent control loop reviewed
- [x] Practical reasoning reviewed
- [x] BDI architecture reviewed
- [x] Difference between desires and intentions understood
- [x] Planning and Block World example reviewed
- [x] Reactive architectures reviewed
- [x] Subsumption architecture reviewed
- [x] Emergent behaviour reviewed
- [x] Hybrid architectures reviewed
- [x] Collaborative Discussion Summary Post completed
- [x] Collaborative Discussion 1 completed
- [x] e-Portfolio link shared
- [x] Development Team Project completed
- [x] Development Team Project contribution documented
- [x] Part 2 – Requirements, Assumptions and Tools completed
- [x] My contribution incorporated into the final Group A report
- [x] Final Group A report retained as teamwork evidence

---

## References

Parasuraman, R., Sheridan, T.B. and Wickens, C.D. (2000) ‘A model for types and levels of human interaction with automation’, *IEEE Transactions on Systems, Man, and Cybernetics – Part A: Systems and Humans*, 30(3), pp. 286–297.

Russell, S.J. and Norvig, P. (2021) *Artificial Intelligence: A Modern Approach*. 4th edn. Harlow: Pearson.

Wooldridge, M.J. (2009) *An Introduction to MultiAgent Systems*. 2nd edn. Chichester: John Wiley & Sons.

Wooldridge, M. and Jennings, N.R. (1995) ‘Intelligent agents: theory and practice’, *The Knowledge Engineering Review*, 10(2), pp. 115–152.
