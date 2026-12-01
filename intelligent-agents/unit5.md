# Intelligent Agents – Unit 5 Reflection

## Agent Communication

---

## What? (Description)

Unit 5 focused on communication between intelligent agents and the mechanisms that allow autonomous agents within a multi-agent system to exchange information, requests, intentions and knowledge.

Communication is important in multi-agent systems because agents rarely operate completely independently. An agent may need to request information, inform another agent about a change, ask another agent to perform an action, or coordinate activities towards a shared objective.

The main concepts introduced in this unit were:

- Speech Act Theory
- Agent Communication Languages (ACLs)
- KQML
- KIF
- Performatives
- Ontologies
- Ontology alignment
- Semantic interoperability
- Correspondence Inclusion Dialogue

---

## Speech Act Theory

Speech Act Theory provides an important theoretical foundation for agent communication.

Austin proposed that language does not simply describe information. An utterance can itself perform an action and potentially change the state of the world (Austin, 1975).

Searle (1969) developed this concept further by identifying several categories of speech acts.

### Representatives

Representatives communicate information or describe a state of affairs.

Example:

`The server is unavailable.`

### Directives

Directives attempt to get another participant to perform an action.

Example:

`Please restart the service.`

### Commissives

Commissives commit the speaker to a future action.

Example:

`I will complete the task.`

### Expressives

Expressives communicate an internal state or attitude, such as thanking or apologising.

### Declarations

Declarations can change a social or institutional state through the act of communication itself.

The important principle for intelligent agents is that communication contains both **content** and **communicative intention**.

---

## Performatives and Propositional Content

The lecture distinguished between two important elements of communication:

1. **Performative**
2. **Propositional content**

The performative identifies the intention of the communication.

Examples include:

- Request
- Inform
- Ask
- Tell
- Reply

The propositional content represents the actual information being communicated.

For example:

`The door is closed.`

could have different communicative meanings.

It may be:

- Information that the door is closed.
- An indirect request to close the door.
- A question about whether the door is closed.

This demonstrates why semantics are important in agent communication.

An agent needs to understand not only the information contained in a message but also the purpose of the communication.

---

## Preconditions and Postconditions

Speech acts can also have associated preconditions and postconditions.

For example, a request should normally make sense if:

- The sender believes the receiving agent can perform the requested action.
- The receiver is capable of understanding the request.
- The sender genuinely wants the requested outcome.

The communication also has an intended result or postcondition.

A request may aim to make the receiving agent aware that the sender wants a particular action to be completed.

This creates a connection between communication and agent planning because messages can influence beliefs, intentions and subsequent actions.

---

## Agent Communication Languages

An **Agent Communication Language (ACL)** provides a structured format through which autonomous agents exchange messages.

ACLs make communication more explicit by distinguishing the communicative intention from the content of the message.

Instead of simply calling a software operation, an autonomous agent may communicate:

`REQUEST`

`INFORM`

`ASK`

`TELL`

This is particularly useful where agents:

- Operate autonomously
- Have different responsibilities
- Maintain independent knowledge
- Make their own decisions
- Need to cooperate or coordinate

---

## KQML

The unit introduced **Knowledge Query and Manipulation Language (KQML)** as an example of an Agent Communication Language.

KQML was developed as part of the DARPA Knowledge Sharing Effort.

KQML provides an outer message structure representing the communicative intention of the message through **performatives**.

Examples introduced in the lecture include:

### Ask-If

Used to ask whether a proposition is true.

### Tell

Used to provide information.

### Perform

Used to request that an action is performed.

### Reply

Used to answer a previous question or request.

The performative helps the receiving agent understand the purpose of a message separately from the content being exchanged.

---

## Example KQML Message

A simplified KQML-style message may look like:

```text
(request
    :sender AgentA
    :receiver AgentB
    :language KIF
    :ontology research
    :reply-with q1
    :content ...
)
