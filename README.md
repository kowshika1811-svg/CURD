# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:08-12-2026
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
~~~
<!DOCTYPE html>
<html>
<head>
<title>Student List</title>
<style>
body { font-family: Arial; background: #f0f2f5; padding: 30px; }
h1 { text-align: center; color: #333; }
.add-btn {
  display: block; width: 180px; margin: 0 auto 20px;
  background: #6c5ce7; color: white; text-align: center;
  padding: 12px; border-radius: 10px; text-decoration: none; font-weight: bold;
}
table { width: 90%; margin: auto; background: white; border-collapse: collapse; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
th { background: #6c5ce7; color: white; padding: 14px; }
td { padding: 12px; text-align: center; border-bottom: 1px solid #eee; }
.edit { color: #00b894; text-decoration: none; font-weight: bold; }
.del { color: #d63031; text-decoration: none; font-weight: bold; }
</style>
</head>
<body>
<h1>🎓 Student List</h1>
<a class="add-btn" href="{% url 'student_create' %}">+ Add New Student</a>
<table>
<tr><th>Name</th><th>Age</th><th>Email</th><th>Course</th><th>Actions</th></tr>
{% for student in students %}
<tr>
<td>{{ student.name }}</td>
<td>{{ student.age }}</td>
<td>{{ student.email }}</td>
<td>{{ student.course }}</td>
<td><a class="edit" href="{% url 'student_update' student.pk %}">Edit</a> | <a class="del" href="{% url 'student_delete' student.pk %}">Delete</a></td>
</tr>
{% endfor %}
</table>
</body>
</html>
~~~



## OUTPUT
<img width="1891" height="1072" alt="Screenshot 2026-12-07 114209" src="https://github.com/user-attachments/assets/35f29073-bc55-4c79-993f-08972df5a475" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


