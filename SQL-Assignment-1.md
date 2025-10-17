# Display all columns from the employees table.

## desc employees;

<img width="968" height="559" alt="image" src="https://github.com/user-attachments/assets/8f538c11-eb41-4208-a9d6-ad53bf6aec2b" />


# Display the first_name and last_name of all employees.

## select first_name,last_name from employees;

<img width="939" height="563" alt="image" src="https://github.com/user-attachments/assets/b0273f1b-db19-4c8d-a463-b4515d8a5a2a" />


# Display the employee_id, job_id, and salary of all employees.

## select employee_id,job_id,salary from employees;

<img width="991" height="530" alt="image" src="https://github.com/user-attachments/assets/a504b526-33ef-4f0a-b3f3-2b16c4cb1989" />


# Display employees whose salary is greater than 10000.

## select employee_id,first_name,last_name,job_id,salary from employees where salary>=10000;

<img width="1089" height="544" alt="image" src="https://github.com/user-attachments/assets/74ffa4e6-6116-4f81-87af-f67db49c4db1" />

# Display employees whose salary is less than 5000.

## select employee_id,first_name,last_name,job_id,salary from employees where salary<=5000;

<img width="1082" height="578" alt="image" src="https://github.com/user-attachments/assets/3fa8f4ae-f882-4c99-a711-7d0938fdfc43" />

# Display employees who belong to department_id = 90.

## select employee_id,first_name,last_name,job_id,salary from employees where department_id=90;

<img width="1079" height="286" alt="image" src="https://github.com/user-attachments/assets/7125f57a-606f-49ea-a4a2-4f74736c9930" />

# Display employees who work as 'IT_PROG'.

## select employee_id,first_name,last_name,job_id,salary from employees where job_id='IT_PROG;

<img width="1087" height="310" alt="image" src="https://github.com/user-attachments/assets/112a0a66-e02b-473c-bb08-b06f92435d89" />


# Display employees whose salary is between 8000 and 12000.

## select employee_id,first_name,last_name,job_id,salary from employees where salary between 8000 and 12000;


<img width="1084" height="572" alt="image" src="https://github.com/user-attachments/assets/16403551-9d70-46fa-ab44-58326aef4f83" />


# Display employees whose department_id is 10, 20, 30.

## select employee_id,first_name,last_name,job_id,salary,department_id from employees where department_id in (10,20,30);

<img width="1270" height="968" alt="image" src="https://github.com/user-attachments/assets/945ab748-1642-4c10-a793-1db0c9986608" />

# Display employees whose department_id is not 50.

## select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id!=50;

<img width="1883" height="996" alt="image" src="https://github.com/user-attachments/assets/5d9e7b85-ba20-4323-8cfb-2a7336978e44" />


# Display employees whose job_id is not 'SA_REP'.

## select employee_id, first_name, last_name, job_id, salary, department_id from employees where job_id!='SA_REP';

<img width="1623" height="996" alt="image" src="https://github.com/user-attachments/assets/2ad53917-f043-4200-8e85-6586bc646b5d" />


# Display employees whose first_name starts with ‘A’.

## select employee_id, first_name, last_name, job_id, salary, department_id from employees where first_name like 'A%';

<img width="1256" height="833" alt="image" src="https://github.com/user-attachments/assets/bd665613-5e07-4984-807f-02a1b2ef8c82" />


# Display employees whose last_name ends with ‘n’.

## select employee_id, first_name, last_name, job_id, salary, department_id from employees where last_name like '%n';

<img width="1626" height="665" alt="image" src="https://github.com/user-attachments/assets/d9398ed6-4cbe-43dd-880d-aab050abf01b" />


# Display employees whose first_name contains the letter ‘e’.

## select employee_id, first_name, last_name, job_id, salary, department_id from employees where first_name like '%e%';

<img width="1069" height="523" alt="image" src="https://github.com/user-attachments/assets/270feffb-4c6d-451d-8cc3-fe9fd0ccf727" />

# Display employees whose manager_id is null.

## select employee_id, first_name, last_name, job_id, salary, department_id, manager_id from employees where manager_id is null;

<img width="1077" height="335" alt="image" src="https://github.com/user-attachments/assets/062201e9-d089-40c7-8a89-0cbb59bd5706" />


# Display employees whose commission_pct is not null.

## select employee_id, first_name, last_name, job_id, salary, department_id, manager_id, comission_pct from employees commission_pct is not null;

<img width="1303" height="631" alt="image" src="https://github.com/user-attachments/assets/8d633e65-5b71-40bb-b19f-9ab1d2167cd3" />


# Display employees who have job_id = 'SA_MAN' and salary greater then 10000.

## select employee_id, first_name, last_name, job_id, salary, department_id from employees where job_id like 'SA_MAN';

<img width="1067" height="432" alt="image" src="https://github.com/user-attachments/assets/b11dbc73-b5f2-4b0c-b4a7-9596d7d3cebc" />


# Display employees who have department_id is 60 or job_id is 'IT_PROG'.

## select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id=60 or job_id like 'IT_PROG';

<img width="1094" height="456" alt="image" src="https://github.com/user-attachments/assets/01b85300-4b30-417a-8adf-364285b25fef" />


# Display employees whose department_id is between 40 and 100.

## select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id between 40 and 100.

<img width="1086" height="562" alt="image" src="https://github.com/user-attachments/assets/4192def8-8ef0-416f-a6b7-b5e61f548c88" />


# Display employees who do not have any commission_pct assigned.

## select employee_id, first_name, last_name, job_id, salary, department_id, commission_pct from employees where commission_pct is null.

<img width="1079" height="460" alt="image" src="https://github.com/user-attachments/assets/8b011c0f-aa72-4461-9b0d-04b4057365fe" />


