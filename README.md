# inheritance
# 1. Create a parent class Person
class Person:
    def init(self, name: str, age: int):
        self.name = name
        self.age = age

    def display_info(self):
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")


# 2. Create child classes
class Student(Person):
    def init(self, name: str, age: int, student_id: str):
        # 3. Use super() to initialize the inherited attributes
        super().init(name, age)
        self.student_id = student_id

    def enroll_course(self, course_name: str):
        print(f"Student {self.name} has successfully enrolled in {course_name}.")

    # 5. Override display_info() to include its unique ID using super()
    def display_info(self):
        super().display_info()
        print(f"Student ID: {self.student_id}")


class Lecturer(Person):
    def init(self, name: str, age: int, employee_id: str):
        # 3. Use super() to initialize the inherited attributes
        super().init(name, age)
        self.employee_id = employee_id

    def teach_course(self, course_name: str):
        print(f"Lecturer {self.name} is now teaching {course_name}.")

    # 5. Override display_info() to include its unique ID using super()
    def display_info(self):
        super().display_info()
        print(f"Employee ID: {self.employee_id}")


# ==========================================
# 4. Create one object of each child class and demonstrate functionality
# ==========================================
if name == "main":
    print("--- Testing Student Object ---")
    # Instantiate Student
    student1 = Student(name="Kwame Mensah", age=21, student_id="SR-2026-004")
    # Demonstrate inherited display_info() / overridden behavior
    student1.display_info()
    # Demonstrate unique method
    student1.enroll_course("Data Structures and Algorithms")

    print("\n--- Testing Lecturer Object ---")
    # Instantiate Lecturer
    lecturer1 = Lecturer(name="Dr. Abena Owusu", age=42, employee_id="EMP-9912")
    # Demonstrate inherited display_info() / overridden behavior
    lecturer1.display_info()
    # Demonstrate unique method
    lecturer1.teach_course("Object-Oriented Programming")
