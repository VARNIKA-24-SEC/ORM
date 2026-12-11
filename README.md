# Ex02 Django ORM Web Application
# Date:
# AIM
To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 Orders

# PROGRAM
```
python
from django.db import models

class Employee(models.Model):
    eid = models.IntegerField(unique=True, help_text="Employee ID")
    name = models.CharField(max_length=100)
    salary = models.IntegerField()
    age = models.IntegerField()
    email = models.EmailField()
```

## admin.py

```
python
from django.contrib import admin
from .models import Employee

class EmployeeAdmin(admin.ModelAdmin):
    list_display = ('eid', 'name', 'salary', 'age', 'email')
    ordering = ('-eid',)

admin.site.register(Employee, EmployeeAdmin)
```
# OUTPUT
<img width="1912" height="985" alt="Screenshot 2026-12-11 012930" src="https://github.com/user-attachments/assets/5074e6f5-5203-4f50-b8ee-2f859583d573" />
<img width="1911" height="983" alt="Screenshot 2026-12-11 013027" src="https://github.com/user-attachments/assets/0f4084bc-db7b-40b4-a7ca-fcf6afa079f1" />
<img width="1915" height="935" alt="Screenshot 2026-12-11 112330" src="https://github.com/user-attachments/assets/10f92716-af84-4ccf-9a59-7f32a0064858" />
<img width="1910" height="1003" alt="Screenshot 2026-12-11 112403" src="https://github.com/user-attachments/assets/9460d9bf-7473-4d45-bfd3-37d86ba8616a" />

# RESULT
Thus the program for creating a database using ORM hass been executed successfully
