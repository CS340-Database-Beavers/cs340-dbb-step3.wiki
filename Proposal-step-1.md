Database Beavers, Inc.
Chase Nairn-Howard and Josiah Humber
Overview:
The following proposal is for a database that will be used by the company “Beavers for
Better” or BB. Beavers for Better is a company of 230 employees that focuses on
creating custom-made, state-of-the-art robotic solutions for their clients. Though they are
exceptional at creating these solutions, they have found that their current organization
methods are causing problems; namely, projects are being completed late due to
misunderstandings about who is, or will be, working on a project.
Additionally, as the company continues to grow, managers want a system that tracks
how many hours each employee is working and what projects they are working on; they
hope such a system can help them keep track of employees, give them insights into their
workflow, and provide better estimates to clients regarding how long a project will take.
All-in-all, Beavers for Better wants a database that will track employees, the projects
employees are working on and how long they are working on them, and each
employee’s payroll.
Database Outline:
❖ employees: The records and employment data of those employed past and present
➢ employee_id: int, PK, NN, UQ
➢ hire_date: date, NN
➢ is_active: tinyint, NN
➢ name: varchar, NN
➢ address: varchar
➢ birthdate: date
➢ Relationships with
■ role_types
● Cardinality: 1:M implemented with role_id as a foreign key in
employees table
● Participation: Mandatory for role_types, not mandatory for employees
■ salaries
● Cardinality: 1:1 implemented with employee_id as a foreign key in
salaries
● Participation: Mandatory for salaries, not mandatory for employees
■ projects
● Cardinality: M:N implemented with employee_id and project_id as
foreign keys of a composite entity employees_projects
● Participation: Not mandatory for employees, not mandatory for
projects
❖ role_types: The job type employees are hired to fill
➢ role_id: int, PK, NN, UQ, AI
➢ role_name: varchar, NN
➢ Relationships with
■ employees
● Cardinality: 1:M implemented with role_id as a foreign key in
employees table
● Participation: Not mandatory for employees, mandatory for role_types
❖ projects: All projects the company has ever assigned an employee to
➢ project_id: int, PK, NN, UQ, AI
➢ is_ongoing: tinyint, NN
➢ perecent_completed: decimal
➢ Relationships with
■ employees
● Cardinality: M:N implemented with employee_id and project_id as
foreign keys of a composite entity employees_projects
● Participation: Mandatory for projects, not mandatory for employees
❖ salaries: All pay rates an employee has ever had
➢ salary_id: int, PK, NN, UQ, AI
➢ effective_date: date, NN
➢ pay_amount: decimal(10,2), NN
➢ Relationships with
■ employees
● Cardinality: 1:1 implemented with employee_id as a foreign key in
salaries
● Participation: Not mandatory for employees, mandatory for salaries
❖ employees_projects: A composite entity used to track employee and project
relationships as well as employee hours spent on a project
➢ employee_id: int, PK, NN
➢ project_id: tinyint, PK, NN
➢ date: date
➢ number_hours: int, ZF
➢ Relationships with
■ employees
● Cardinality: 1:M implemented with employee_id as a foreign key in
composite entity employees_projects
● Participation: Mandatory for employees, not mandatory for
employees_projects
■ projects
● Cardinality: 1:M implemented with project_id as a foreign key in
composite entity employees_projects
● Participation: Mandatory for projects, not mandatory for
employees_projects
ER Diagram
![image](https://github.com/CS340-Database-Beavers/cs340-dbb-step3/assets/29244571/a05a0858-1694-4163-aad2-c10b64e5d45d)
