[New Python.File.py](https://github.com/user-attachments/files/36040713/New.Python.File.py)
class Student:

    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def calculate_grade(self):

        if self.marks < 0 or self.marks > 100:
            return "Invalid Marks"

        elif self.marks >= 90:
            return "A"

        elif self.marks >= 75:
            return "B"

        elif self.marks >= 50:
            return "C"

        else:
            return "Needs Improvement"


# Creating a list of students
students = []

try:
    s1 = Student("Arun", 95)
    s2 = Student("Kumar", 80)
    s3 = Student("Ravi", 65)
    s4 = Student("Raj", 40)
    s5 = Student("Ram", 110)

    students.append(s1)
    students.append(s2)
    students.append(s3)
    students.append(s4)
    students.append(s5)

    # Displaying student results
    for student in students:
        print("Name:", student.name)
        print("Marks:", student.marks)
        print("Grade:", student.calculate_grade())
        print("--------------------")

except ValueError:
    print("Invalid input!")
