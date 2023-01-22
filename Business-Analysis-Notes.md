# [Business Analysis Link (note no sponsor)](https://github.com/orgs/egmarshall7391/projects/1/views/1?pane=issue&itemId=18625664)

# Business Requirements Specification (BRS)
A BRS is a document that categorizes the why, the how, and the what behind a development or change in a business's system.
# Reading Notes
## [Business or Mission Analysis](https://www.sebokwiki.org/wiki/Business_or_Mission_Analysis)
Mission Analysis - focuses on identification of primary purpose of solution, not necessarily what the stakeholders want. \
- Market Analysis - another term for Mission analysis, identify, characterize, and asses operational problems or opportunities in an enterprise.
- Defines action needs/desires not functions, focus on defining problems, not solutions.\
ConOps - the organizational level document that serves as a basis for organizational directives of the business and systems\
OpsCon - describes what the system will do and why\
- Informed by the ConOps
- User oriented

Once the problems are defined, alternative solutions are explored
- e.g. alternative satellite orbital parameters for a constellation (idk, was in the wiki)
- Analysis, modeling, simulation, and trade studies are employed to select alternative approaches.
 
Process Approach Activates
1.	Review and understand enterprise mission, vision, and ConOps
2.	
2.	Find gaps/opportunities in future evolutions
a.	Find current problems
b.	Analyze Political, economic, social, technological, environmental, and legal factors 
c.	Define mission business and problem/opportunity as well as its context and key parameters with out focusing on a solution
3.	Examine and evaluate solution space
a.	Stakeholder identification
b.	High level operational states or use cases
c.	Identify candidate solutions
d.	Identify current systems/products/services that may need addressing for operational or functional modifications
e.	What potential services may be needed 
4.	Modeling/simulation/etc. to understand feasibility and value of alternative candidate solutions. Review with stakeholders and experts
5.	Basic operational market strategy or business models
6.	Eval alternatives and select best
a.	Trade studies for alternatives discrimination
7.	Provide feedback on feasibility, market factors and Alternatives 
8.	Define preliminary deployment/support/retirement concepts
characterize, and asses operational problems or opportunities in an enterprise.
## [IEEE 29148:2018](https://standards.ieee.org/ieee/29148/6937/)
Section 6.2 (See also [IEEE 15288:2015 6.4.1.3a](https://standards.ieee.org/ieee/15288/5673/), [IEEE 12207:2017 6.4.1.3a](https://standards.ieee.org/ieee/12207/5672/))
### A BA or MA defines the problem/opportunity, the solution space, and finds potential solution sets for said problem/opportunity. 
- Also life cycle stages of project are defined
- A preferred solution class is selected
- support systems or services are stated
- traceability is established
### Prepare for Business or Mission Analysis
1. Review, Define, problems/opportunities and strategy.
2. Identify and obtain access to necessary systems and services
### Define Problem/Opportunity space and analyze them in context, also analyze customer reactions 
### Characterize solution space
- define concepts in Lifecycle stages; identify stakeholders, be wary of safety hazards.
1. Acquisition concept: how solution is acquired
2. Deployment Concept: validation, delivery, and introduction
3. Support Concept: operational, engineering, maintenance, supply, training
4. Retirement Concept: shutdown process
- Find differing solution classes
- Manage business or Mission analysis: maintain traceability between problems and opportunities.\
 \
### Section 8.2.2 BRS Example Outline
- Business Requirements Specification: describes motivation, policies/rules, and documentation from stakeholders.
- Info should be specified by the business
![image](https://user-images.githubusercontent.com/5509462/213933009-90f46ad9-2d8d-4f8e-8ace-05a0801900ba.png)
### Section 9.3: BRS Content
1. Overview: defines content
2. Purpose: reasoning and background for change
3. Scope: limit what is being changed
4. Overview: Describe interrelation of concerned domains 
5. List Major Stakeholders and how they influence the business
6. Environment: define pertinent factors for eliciting stakeholders related to system of interest
7. Mission, Goals, and Objectives: Describe desired results
8. Model: methods to achieve mission, goals, and objectives
9. Information Environment: Project portfolio, long term plan, database config
10. business Process: how does system support business activities
11. Policies and Rules of Business: self explanatory
12. Operational Constraints: ditto
13. Operational Modes: include a manual operational mode for if the system is down
14. Define level of quality. 
15. Business structure: only those parts relevant to the system
16. High level operational concept: how does it work, omit the small details.
17. Describe human interaction scenarios. 
18. Acquisition, deployment, support, retirement
19. Constraints, especially cost and schedule
## [An Introduction to Business Analysis and the Business Analyst Process Framework](https://www.bridging-the-gap.com/business-analysis-process/)
1. Orientation - Assert position and find relevant project info such as relevant stakeholders, project history, and existing systems and processes for integration
2. Discover primary Business objectives - Find the "Why" for the project, conflict resolution, and clarify objectives.
3. Define Scope - Draft scope statement, make sure team members know what their contributions lead to.
4. Formulate BA plan - select deliverables given scope and methodology, also timelines for deliverables.  
## "Software Requirements" Weigers book Ch. 4 The business analyst
- Business analyst is the main interpreter between the stakeholders and developers
- a BA is a role, not a title so it may go by other names
- even Agile projects need a BA
### Tasks
1. Define Requirements based on Stakeholder's needs and plan approach to obtain them.
2. Identify stakeholder and user classes to get representatives from each
3. Elicit, analyze, document, and communicate requirements, even implicit ones. make sure to keep them in scope
4. Validate, prioritize, and manage requirements - make sure that they are possible and doable with the most important given priority
### Essential Skills
 - The book goes on to list a series of skills that encompass the ideal human being in the modern day workforce. While SWE students may have some or most of these, most people will need to work on at least a few to obtain the perfection expected of a BA.
- Next the book goes over how every background has an advantage and disadvantage when transitioning to a BA role. As I am a Rookie, I must quickly learn on the job how to do everything. On the bright side, I bring an invaluable new perspective to the table.\
### How to be a BA in an Agile environment:
1. Define a lightweight, flexible requirements process and adapt it as the project warrants.
2. Ensure that requirements documentation is at the right level.
3. Help determine the best approach to document the backlog
4. Apply facilitation and leadership skills to ensure that stakeholders are talking to one another frequently about requirements needs, questions, and concerns.
5. Help validate that customer needs are accurately represented in the product backlog, and facilitate backlog prioritization
6. Work with customers when they change their minds about requirements and priorities, and help record those changes.
## "Software Requirements" Weigers book Ch. 5 Establishing the business requirements
- Business requirements are sets of info that describe problems/opportunities that need to be solved by a solution. they are made up by opportunities, objectives, metrics, and vision statements.
- focus on the benefits that the project provides
- BAs ensure that everyone stays on track while making the BRS
- There must be an actual **_benefit_** to the business in order to go ahead and make something a requirement.
- Product Vision: the ultimate product to achieve the objectives specified in the BRS. Also Where we are hoping to go.
- Product Scope: the portion of the Vision that the current project/iteration will address. Also what/where we are talking about currently.
- Vision must solve the problem.
- Scope is a dynamic view and only solidified for the current project/iteration. vision is the Big picture of where the project iterations are going.
- Beware of conflicting requirements and try to bring them up to the most in charge person quickly.
- Beware of scoop creep due to trying to please everyone.
### Vision and Scope Document 
Vision and Scope Document: actually lies out the vision and scope so that they are documented and thus can be bureaucratically approved by the powers that be. \
#### 1. Business Requirements: What are the Benefits
1. Background: why this is happening
2. Business opportunity: describe what is being solved or improved or the opportunity being exploited and why. Describe problems that cannot be solved with out the solution and why it is good.
3. Business objectives: state the improvements that the solution will provide in a quantifiable manner.
4. Success metrics: state how the stakeholders will know that it is working. This might be during or after completion of the solution. choose what is important to the business, not what is easy to measure.
5. Vision statement: For, who, the (product), is (product category), that (what it does, how it is special), unlike (alternatives), our product (state differentiation and advantages)
6. Risks: what is risky about developing or not developing this product. competition, timing, acceptance, implementation, impacts on business.
7. Assumptions and dependencies: look for stakeholder assumptions during elicitation, be sure to track any dependencies so one can know how they can limit the project at hand
#### 2. Scope and Limitations: Don't accept every suggestion as a requirement
1. Major Features: list those, focus on what makes the new product different.
2. Scope of initial release: don't try to add everything at first, keep it to what your team can do.
3. Scope of subsequent releases: build a road map, it helps.
4. Limitations and exclusions: What a stakeholder might expect but are not planned in current or future releases of the product.
#### 3. Business Context
1. Stakeholder profiles: Break them into groups but focus on important classes such as different types of customers. Don't worry about groups like legal staff who review your work, they will make themselves known (see page 90 in the text for a good list).
2. Project Priorities: features, quality, schedule, cost, staff; Degrees of freedom are adjusted to achieve the success drivers within constraints. In other words, change what you can to achieve what you must with out breaking the limits.
3. Deployment considerations: What do we need to make this work in the real world.
### Scope representation techniques
1. Context diagram: what external entities interface with the system and how does that affect the scope
2. Ecosystem map: What systems interact with the product and how might they need to be changed.
3. Feature tree: organize features in logical groups based on hierarchy. 
4. Event list: what external events could trigger behavior in the system. compliments context diagram and ecosystem map
### Keeping the Scope in Focus
- Always check to make sure that requirements are in scope.
- Determine if the new requirements are good for this iteration, the next, or out of scope but important enough that the scope should be broadened.
- Business objectives are for making scope decisions. 
- try to quantify the features' contribution towards the business objectives
- When scope increases, budget, resources, schedule, and staff will probably have to be reworked. 
- Clear objectives allow one to make a useful product.