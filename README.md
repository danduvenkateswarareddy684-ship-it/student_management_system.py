# 🎓 Student Management System
#students details store in(name, roll number, marks)
# Add, display, and search functions tho simple student management system create chesamu.

students = []

def add_student(name, roll, marks):
    student = {"name": name, "roll": roll, "marks": marks}
    students.append(student)
    print(f"{name} added successfully!")

def display_students():
    print("\n--- Student Details ---")
    for s in students:
        print(f"Name: {s['name']}, Roll: {s['roll']}, Marks: {s['marks']}")

def search_student(roll):
    for s in students:
        if s["roll"] == roll:
            print(f"Found: {s['name']} - Marks: {s['marks']}")
            return
    print("Student not found!")

# Example Usage
add_student("Ravi", 101, 88)
add_student("Priya", 102, 92)
display_students()
search_student(102)
