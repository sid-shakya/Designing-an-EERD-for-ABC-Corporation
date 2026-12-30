# Designing an EERD for ABC Corporation

## Objective
This project turns a set of business rules for a company into an enhanced entity-relationship diagram (EERD). The diagram shows how departments, employees, and three kinds of employees are stored and linked in a relational database. Getting these structures right matters because employee and salary records are sensitive, and a clear design makes it easier to control who can see and change them.

## Skills Learned
- Turning business rules into entities, attributes, and relationships
- Modeling a specialization, where one entity splits into subtypes
- Choosing primary and foreign keys for each table, including keys that double as foreign keys
- Setting cardinality and optionality on both sides of a relationship
- Checking a diagram against the business rules, not just against an AI answer
- Using consistent naming conventions for tables, attributes, and relationships

## Tools Used
- Lucid (diagram tool used to draw the EERD)
- Claude (AI tool used to check my diagram and explain its labels)
- Canvas (learning platform where Lucid is accessed)

## Steps

### Part 1: Reading the Business Rules
I read the company rules: five departments, many employees per department, and three employee types. Sales representatives earn a commission, technical support staff must hold certifications, and administrators have a title and a bonus. I used these rules to decide which data belongs in each table.

### Part 2: Drawing the EERD
I started with the Department and Employee tables and the split of employees into sales representatives, technical support, and administrators. I used the course sample database as a reference for the rest of the diagram. Each department employs one or more employees, and each employee belongs to one department. Each employee has one employee type. The three subtype tables share the Employee_ID as both their primary key and their foreign key, which links each one back to the employee record. The split is labeled with the letter d, which marks it as a disjoint specialization.

![Ref 1: The completed EERD for ABC Corporation, with Department, Employee, Employee_Type, and the Sales_Representative, Technical_Support, and Administrator subtypes.](images/ref1.png)
*Ref 1: The completed EERD for ABC Corporation, with Department, Employee, Employee_Type, and the Sales_Representative, Technical_Support, and Administrator subtypes.*

### Part 3: Checking Labels and Using AI Responsibly
I used Claude to check the (0, N) and (1, 1) labels and to explain why each one belonged where it did. I also asked about the specialization symbol, whether the split should be partial or complete, and whether the subtypes should be disjoint or overlapping. I used these explanations to make decisions, then checked every label against the business rules myself before deciding whether to keep or change it.
