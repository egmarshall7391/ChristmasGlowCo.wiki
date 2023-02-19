# General Requirement Statement Notes
* Requirement: property that must be exhibited to solve a real problem
* For software, they are typically a complex combination of of various people connected to the environmental feature that is built for operation
* Must be verifiable as an individual feature as a functional requirement or at system level as non-functional requirement
## Product and Process Requirements
* A process requirement is a constraint on **how** software is developed while a product requirement is a constraint on **what** is developed. E.G. "The software is made in this _manner_" vs. "The software shall do _this_.
* sometimes there implicit requirements such as choice of verification technique.
## Functional and Nonfunctional Requirements
* A functional requirement is based on what the product **needs** to do while non-functional requirements are based on how (well) it does it. put another way, functional requirements are features while non-functional requirements are quality constraints
## Requirements Construct
* A good requirement must: solve a problem, objective, or concern; be measurable; have constraints; specific to a stakeholder or capability; be verifiable.
* A requirement unifies a need and its constraints/conditions
* Must us shall (except in agile user stories); not use 'are', 'is', 'was', 'should', 'may', negative statements (e.g. shall not), passive voice (use active)
* Condition-subject-action-object-constraint; subject-action-constraint
* Conditions are measurable attributes (qual. or quan.)
* Constraints can be for all, some, one, or no requirements but are restrictions on the solution
* Requirements may be ranked
## Characteristics of Individual Requirements
* Necessity: with out the requirement, an essential part of the solution will be lost. Time sensitivity is defined if applicable.
* Appropriateness: the requirement's detail and abstraction must match the level of that which it is required.
* The requirement must be unambiguous and direct, only interpreted in one way.
* Complete: not missing important pertinent constraints.
* singular: the requirement addresses only one thing, if addressing 2+ then make 2+ requirements
* The requirement must be feasible according to cost, schedule, and technical knowhow with acceptable risk
* Verifiable: must be provable to the customer's satisfaction (helps to be measurable here)
* Correct according to what it needs to address
* When applicable, it must conform to written templates (see point 4 in reqs. const.)
## Requirements Language Criteria
* Clearly and **directly** state the **WHAT** not the **HOW**.
* do not be ambiguous.
* Assumptions must be documented and validated.
## Requirements Attributes
* Attributes help in identifying, managing, and understanding requirements.
* E.G.
> * requirements should be uniquely identified permanently (once created)
> * have a version number
> * have an maintenance owner
> * priority according to stakeholder
> * risk valuation 
> * captured and reasoned rationale
> * assigned difficulty
> * Type (examples)
> > * Functional **or** functional **and** performance, Quantitively
> > * Interface or how the system interacts with other systems.
> > * Process: compliance with laws, regulations; administrations requirements, relationships, and specific directives.
> > * Quality (non-functional): measurable qualities like reliability, portability, etc.
> > * Usability (Quality in use): IDK, not enough detail
> > * Human factors: measurable capabilities like efficiency or satisfaction, including usability. 
# Sample Requirement Statement

When the "Start Job" button in the "Work Start and Stop" Section is pressed and enabled, the Christmas Glow Co. Inventory and Cost tracking Application shall calculate an estimate of the time to arrival for the next customer on the list with an accuracy of 30 minutes for 80% of cases.

## Characteristics of This Individual Requirement
* Necessity: This requirement is an essential capability of the prospective Application. 
* Appropriate: This requirement is specific about what is calculated when the specific action occurs. Further more the button feature was specifically requested by the product manager.
* Unambiguous: This requirement leaves no room for misinterpretation of what one of the functions of the "Start Job" button does or its estimation constraints.
* Complete: This requirement specifies what is calculated and to what accuracy it calculates to along with the amount of error.
* Singular: While a lot more will happen when the "Start Job" button is pressed, this is a single one of the requirements of that button which is a more complex collection of features itself
* Feasible: The estimation of how long a house will take will be preloaded into the database by the manager or owner, possibly assisted by previous data, and the travel time will be based on a third party's approximation. However, the closeness of locations located together should ensure that the estimation deviation remains low.
* Verifiable: Once in use, the system is easily testable via comparing the actual arrival time to the logged estimation window. if it is consistently inaccurate, this will be known and a fix can be investigated or the requirement adjusted.
* Correct: Product Manager "it should have like a check-in/check-out button that send the next costumer the arrival time to their house". This requirement is based directly on that quote.
* Conforming: The constraint follows the Condition-Subject-Action-Object-Constraint format:
> **[Condition]** When the "Start Job" button in the "Work Start and Stop" Section is pressed and enabled, **[Subject]** the Christmas Glow Co. Inventory 
> and Cost tracking Application _Shall_ **[Action]** calculate an estimate of the time to arrival for **[Object]** the next customer on the list
> **[Constraint(s) of action]** with an accuracy of 30 minutes for at least 80% of cases.
## Requirements Language Criteria
* No "how" is stated, only "what"
* There are no superlatives, subjective language, vague pronouns (the application is addressed as such), ambiguous terms, open-ended/non-verifiable, comparative phrases, loopholes (states what it does directly), and terms of totality (at least 80% instead of all)
* Incomplete references: the reset of the attributes are found below, as required by the assignment, (partially) completing the requirement.
## Requirements attributes
* Identification: Requirement ID: "Start Job button enable process 1"
* Version number: 1.0
* Owner(s)
> * Developer Owner: Elliot Marshall
> * Customer Owner: Anthony Underhill
* Stakeholder Priority: High
* Risk: undetermined due to lack of information
* Rational: In order to provide better customer service, customers are to be texted updated arrival times when they are the next on the list for installation that day. This is done to prevent surprises to the customer and allow for pre-arrival activities (bringing pets inside, moving vehicles, etc.)
* Difficulty: undetermined due to lack of information
* Type: This is a product requirement as it specifies what the application should do, not how to go about doing it.