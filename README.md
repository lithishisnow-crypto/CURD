# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
models.py
class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
    emailid = models.EmailField(default="unknown@example.com")
    marks = models.FloatField(default=0.0)
    gender = models.CharField(max_length=10, default="Unknown")
    rollno = models.CharField(max_length=20, unique=True, null=True, blank=True)

    def __str__(self):
        return self.name
  
admin.py

from django.contrib import admin
from .models import Student

admin.site.register(Student)

## OUTPUT
<img width="1127" height="605" alt="Screenshot 2026-12-04 201645" src="https://github.com/user-attachments/assets/9629a446-fbf7-4bf0-986c-89eef4c82c7d" />
<img width="1917" height="627" alt="Screenshot 2026-12-05 102337" src="https://github.com/user-attachments/assets/8a0a466d-9eb8-48f3-9ffa-7631ec6e65a4" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


