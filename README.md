def get_employee_details():
    name = input("Enter Employee Name: ")
    emp_id = input("Enter Employee ID: ")
    department = input("Enter Department: ")
    basic_salary = float(input("Enter Basic Salary: "))
    return name, emp_id, department, basic_salary
def calculate_salary(basic_salary):
    hra = basic_salary * 0.20     # 20% House Rent Allowance
    da = basic_salary * 0.10      # 10% Dearness Allowance
    pf = basic_salary * 0.12      # 12% Provident Fund deduction

    gross_salary = basic_salary + hra + da
    net_salary = gross_salary - pf

    return hra, da, pf, gross_salary, net_salary
def print_salary_slip(name, emp_id, department, basic, hra, da, pf, gross, net):
    print("\n============== EMPLOYEE SALARY SLIP ==============")
    print("Employee Name   :", name)
    print("Employee ID     :", emp_id)
    print("Department      :", department)
    print("-----------------------------------------------")
    print("Basic Salary    : Rs.", basic)
    print("HRA (20%)       : Rs.", hra)
    print("DA (10%)        : Rs.", da)
    print("PF Deduction    : Rs.", pf)
    print("-----------------------------------------------")
    print("Gross Salary    : Rs.", gross)
    print("Net Salary      : Rs.", net)
    print("================================================")
name, emp_id, department, basic = get_employee_details()
hra, da, pf, gross, net = calculate_salary(basic)
print_salary_slip(name, emp_id, department, basic, hra, da, pf, gross, net)







OUTPUT:

Enter Employee Name: DIVYA
Enter Employee ID: 0359
Enter Department: COMPUTER SCIENCE
Enter Basic Salary: 4000

============== EMPLOYEE SALARY SLIP ==============
Employee Name   : DIVYA
Employee ID     : 0359
Department      : COMPUTER SCIENCE
-----------------------------------------------
Basic Salary    : Rs. 4000.0
HRA (20%)       : Rs. 800.0
DA (10%)        : Rs. 400.0
PF Deduction    : Rs. 480.0
-----------------------------------------------
Gross Salary    : Rs. 5200.0
Net Salary      : Rs. 4720.0
================================================
