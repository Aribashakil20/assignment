# Assignment Question 6 — Django Student App

## Question

> Develop a Django project named `college_project` and create an application named `studentApp` within the project. Configure the application by activating it in the `INSTALLED_APPS` section of `settings.py`. Design a basic `Student` model inside `models.py` containing the fields `name` (CharField with max_length=100) and `age` (IntegerField). Implement the `__str__()` method to return the name of the student. Perform database migration and register the model in the Django administration site. Finally, demonstrate the working of the model by creating at least one Student entry through the admin interface.

---

## Question Explained in Simple Words

We need to build a brand new Django project (separate from the blog project) that manages student data. The project should:
- Have a `Student` model with just two fields: name and age
- Allow us to add/view students through the Django admin panel
- Store the data in a database using migrations

---

## Step-by-Step Solution

---

### Step 1 — Create the Django Project

**Command:**
```bash
django-admin startproject college_project .
```

**What it does:**
Creates a new Django project named `college_project`. The `.` places all files directly in the current folder.

**Files created:**
```
college_project/
├── college_project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── manage.py
```

---

### Step 2 — Create the `studentApp` Application

**Command:**
```bash
python manage.py startapp studentApp
```

**What it does:**
Creates a Django application named `studentApp` inside the project. Apps are self-contained modules that handle a specific feature — here, managing students.

**Files created:**
```
studentApp/
├── __init__.py
├── admin.py
├── apps.py
├── migrations/
│   └── __init__.py
├── models.py
├── tests.py
└── views.py
```

---

### Step 3 — Register the App in `INSTALLED_APPS`

**File:** `college_project/settings.py`

**Change made:**
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'studentApp',    # <-- Added this line
]
```

**Why:** Django only recognizes an app if it is listed here. Without this, migrations and admin for `studentApp` will not work.

---

### Step 4 — Create the `Student` Model

**File:** `studentApp/models.py`

**Code written:**
```python
from django.db import models


class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()

    def __str__(self):
        return self.name
```

**Fields explained:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | `CharField(max_length=100)` | Stores the student's name, max 100 characters |
| `age` | `IntegerField()` | Stores the student's age as a whole number |

**`__str__()` method:** Returns the student's `name` so the admin panel and shell show readable names like `Ariba Shakil` instead of `Student object (1)`.

---

### Step 5 — Register the Model in Admin

**File:** `studentApp/admin.py`

**Code written:**
```python
from django.contrib import admin
from .models import Student

admin.site.register(Student)
```

**Why:** This makes the `Student` model visible and manageable through Django's admin interface at `/admin/`.

---

### Step 6 — Run Database Migrations

**Step 6a — Create migration file:**
```bash
python manage.py makemigrations
```

**Output:**
```
Migrations for 'studentApp':
  studentApp\migrations\0001_initial.py
    + Create model Student
```

This creates `studentApp/migrations/0001_initial.py` which describes how to create the `studentapp_student` table in the database.

**Step 6b — Apply migration to the database:**
```bash
python manage.py migrate
```

**Output (relevant line):**
```
Applying studentApp.0001_initial... OK
```

This creates the actual database table that stores student records.

---

### Step 7 — Create a Superuser

**Command:**
```bash
python manage.py createsuperuser
```

Credentials used:
- **Username:** `admin`
- **Email:** `admin@example.com`
- **Password:** `admin123`

---

### Step 8 — Start the Server and Add a Student

**Command:**
```bash
python manage.py runserver
```

**Steps to add a Student via admin:**
1. Open browser → `http://127.0.0.1:8000/admin/`
2. Log in with `admin` / `admin123`
3. Click **Student App → Students → Add Student**
4. Fill in:
   - **Name:** `Ariba Shakil`
   - **Age:** `21`
5. Click **Save**

A sample student was also created via the Django shell to confirm it works:

```python
from studentApp.models import Student
Student.objects.create(name='Ariba Shakil', age=21)
# Output: <Student: Ariba Shakil>
```

The `__str__()` method makes the object display as `Ariba Shakil` instead of `Student object (1)`.

---

## Final Project Structure

```
college_project/
├── college_project/
│   ├── __init__.py
│   ├── settings.py      ← 'studentApp' added to INSTALLED_APPS
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── studentApp/
│   ├── __init__.py
│   ├── admin.py         ← Student registered here
│   ├── apps.py
│   ├── migrations/
│   │   ├── __init__.py
│   │   └── 0001_initial.py   ← Auto-generated migration
│   ├── models.py        ← Student model defined here
│   ├── tests.py
│   └── views.py
├── db.sqlite3           ← SQLite database
└── manage.py
```

---

## Summary of All Commands

```bash
# 1. Create the Django project
django-admin startproject college_project .

# 2. Create the studentApp application
python manage.py startapp studentApp

# 3. Create migration file for Student model
python manage.py makemigrations

# 4. Apply migrations to the database
python manage.py migrate

# 5. Create admin superuser
python manage.py createsuperuser

# 6. Run the development server
python manage.py runserver
```

---

## Expected Outcomes

- Visiting `http://127.0.0.1:8000/admin/` shows the Django admin login page
- After logging in, **Student App → Students** section is visible
- Clicking **Add Student** and filling the form saves a student to the database
- The saved student displays by their **name** (due to `__str__()`) in the student list

---

# Assignment Question 7 — Extra Fields, Ordering & Migration

## Question (In Simple Words)

We already have a basic `Student` model with just `name` and `age`. This question asks us to make it more complete by:
1. Adding a `roll_number` field — to store the student's unique roll number
2. Adding a `created` field — to automatically record when a student record was added
3. Adding a `Meta` class — to make students appear in alphabetical order by name everywhere in Django (admin, queries, etc.)
4. Running migrations — to update the actual database table with these new columns

---

## Solution (In Simple Words)

- `roll_number` is a `CharField` — roll numbers can contain letters and numbers (like "CS101"), so we use CharField instead of IntegerField.
- `created` uses `auto_now_add=True` — Django automatically sets this to the current date and time when a new student is saved. You cannot manually change it.
- `Meta` class with `ordering = ['name']` — no `-` prefix means ascending (A to Z). Adding `-` would mean descending (Z to A).
- The migration was written manually because existing rows in the database block Django's interactive prompt in this environment.

---

## Step-by-Step Implementation

---

### Step 1 — Update `studentApp/models.py`

**Full updated code:**
```python
from django.db import models


class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
    roll_number = models.CharField(max_length=20)
    created = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['name']

    def __str__(self):
        return self.name
```

**New additions explained:**

| Addition | Type & Options | What it does |
|----------|---------------|-------------|
| `roll_number` | `CharField(max_length=20)` | Stores roll number like "CS101", max 20 characters |
| `created` | `DateTimeField(auto_now_add=True)` | Auto-set to current datetime when student is first created, read-only |
| `class Meta` | `ordering = ['name']` | All queries return students sorted A→Z by name automatically |

---

### Step 2 — Create the Migration

Because existing student records are in the database, Django's interactive `makemigrations` prompt cannot run non-interactively. The migration was written manually as `studentApp/migrations/0002_student_extra_fields.py`:

```python
from django.db import migrations, models
import django.utils.timezone


class Migration(migrations.Migration):

    dependencies = [
        ('studentApp', '0001_initial'),
    ]

    operations = [
        migrations.AddField(
            model_name='student',
            name='roll_number',
            field=models.CharField(default='N/A', max_length=20),
            preserve_default=False,
        ),
        migrations.AddField(
            model_name='student',
            name='created',
            field=models.DateTimeField(auto_now_add=True, default=django.utils.timezone.now),
            preserve_default=False,
        ),
        migrations.AlterModelOptions(
            name='student',
            options={'ordering': ['name']},
        ),
    ]
```

**Key points:**
- `dependencies` links to `0001_initial` so Django applies migrations in correct order.
- `default='N/A'` on `roll_number` fills the existing row (Ariba Shakil) with `'N/A'` as a one-off value. `preserve_default=False` means this default is NOT stored permanently on the field.
- `default=django.utils.timezone.now` on `created` fills existing rows with the current time as a one-off value. `preserve_default=False` same reason — field stays as `auto_now_add=True` only.
- `AlterModelOptions` applies the `ordering = ['name']` Meta setting to the database layer.

> **Note:** On a fresh project with no data, `python manage.py makemigrations` generates this file automatically and interactively.

---

### Step 3 — Apply the Migration

**Command:**
```bash
python manage.py migrate
```

**Output:**
```
Running migrations:
  Applying studentApp.0002_student_extra_fields... OK
```

This adds the `roll_number` and `created` columns to the `studentapp_student` table in `db.sqlite3`.

---

### Step 4 — Verify in Admin

1. Run: `python manage.py runserver`
2. Go to `http://127.0.0.1:8000/admin/`
3. Log in with `admin` / `admin123`
4. Click **Student App → Students → Add Student**
5. You will now see:
   - **Name** field
   - **Age** field
   - **Roll number** field (new)
   - **Created** field is NOT shown in the form — it is automatic and read-only
6. Add multiple students — they will appear in alphabetical order by name in the list

---

### Step 5 — Verify Migration Applied

```bash
python manage.py showmigrations studentApp
```

Expected output:
```
studentApp
 [X] 0001_initial
 [X] 0002_student_extra_fields
```

Both boxes checked means both migrations are applied successfully.

---

## Expected Outcomes

- Admin **Add Student** form shows `roll_number` field (new)
- `created` is auto-set when a student is saved (not shown in form, visible in shell)
- Students are listed in alphabetical order by name (A → Z) in admin and all queries
- Migration `0002_student_extra_fields` is applied successfully to the database

---

# Assignment Question 8 — Department Model & ForeignKey Relationship

## Question (In Simple Words)

Right now the `Student` model stands alone — there is no concept of which department a student belongs to. This question asks us to:

1. Create a new **`Department` model** with two fields: `dept_name` (the department's full name) and `dept_code` (a short code like "CS", "IT").
2. Link each **Student to a Department** using a `ForeignKey` — meaning many students can belong to one department (many-to-one relationship).
3. Set up **CASCADE deletion** — if a department is deleted, all students in that department are automatically deleted too.
4. Register `Department` in admin so we can manage it from the admin panel.
5. Run migrations to update the database with these changes.

---

## Solution (In Simple Words)

- A `ForeignKey` is how Django creates a relationship between two models. It stores the ID of the related department inside the student's row in the database.
- `on_delete=CASCADE` means the relationship is strict — no department = no students (they get deleted together).
- `related_name='students'` allows reverse access — from a department object, you can get all its students by writing `department.students.all()`.
- `null=True, blank=True` means the department field is optional — existing students don't need a department assigned immediately, which also allows `makemigrations` to run without needing a default value.

---

## Step-by-Step Implementation

---

### Step 1 — Update `studentApp/models.py`

**Full updated code:**
```python
from django.db import models


class Department(models.Model):
    dept_name = models.CharField(max_length=100)
    dept_code = models.CharField(max_length=20)

    def __str__(self):
        return self.dept_name


class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
    roll_number = models.CharField(max_length=20)
    created = models.DateTimeField(auto_now_add=True)
    department = models.ForeignKey(
        Department,
        on_delete=models.CASCADE,
        related_name='students',
        null=True,
        blank=True,
    )

    class Meta:
        ordering = ['name']

    def __str__(self):
        return self.name
```

**`Department` model explained:**

| Field | Type | Description |
|-------|------|-------------|
| `dept_name` | `CharField(max_length=100)` | Full name e.g. "Computer Science" |
| `dept_code` | `CharField(max_length=20)` | Short code e.g. "CS" |
| `__str__()` | returns `dept_name` | Admin shows the name instead of "Department object (1)" |

**`department` ForeignKey on Student explained:**

| Option | What it means |
|--------|--------------|
| `Department` | Links to the `Department` model |
| `on_delete=models.CASCADE` | Delete the department → all its students are deleted too |
| `related_name='students'` | From a department: `dept.students.all()` gives all students in it |
| `null=True` | Database column can store NULL (no department assigned) |
| `blank=True` | Django form/admin allows leaving the field empty |

**Relationship type:** Many-to-One — one department has many students, but each student belongs to only one department.

---

### Step 2 — Update `studentApp/admin.py`

**Updated code:**
```python
from django.contrib import admin
from .models import Student, Department

admin.site.register(Department)
admin.site.register(Student)
```

- Imported `Department` and registered it so it appears in the admin panel.
- `Student` registration remains unchanged.

---

### Step 3 — Run Migrations

**Command:**
```bash
python manage.py makemigrations
```

**Output:**
```
Migrations for 'studentApp':
  studentApp\migrations\0003_department_student_department.py
    + Create model Department
    + Add field department to student
```

This time `makemigrations` ran automatically without any interactive prompt because `null=True` on the `department` field means existing rows can store `NULL` — no default value needed.

**Apply the migration:**
```bash
python manage.py migrate
```

**Output:**
```
Applying studentApp.0003_department_student_department... OK
```

This creates the `studentapp_department` table and adds a `department_id` column to the `studentapp_student` table.

---

### Step 4 — Verify in Admin

1. Run: `python manage.py runserver`
2. Go to `http://127.0.0.1:8000/admin/`
3. Log in with `admin` / `admin123`
4. You will now see two models under **Student App**:
   - **Departments** (new)
   - **Students**

**To test the relationship:**
1. Click **Departments → Add Department**
   - Dept name: `Computer Science`
   - Dept code: `CS`
   - Click Save
2. Click **Students → Add Student**
   - Fill name, age, roll number
   - **Department** dropdown now shows "Computer Science" — select it
   - Click Save
3. The student is now linked to the department

**To test CASCADE deletion:**
1. Go to **Departments** → delete "Computer Science"
2. Go to **Students** — all students assigned to that department are automatically deleted

---

### Step 5 — Verify All Migrations Applied

```bash
python manage.py showmigrations studentApp
```

Expected output:
```
studentApp
 [X] 0001_initial
 [X] 0002_student_extra_fields
 [X] 0003_department_student_department
```

---

## Files Changed

| File | What changed |
|------|-------------|
| `studentApp/models.py` | Added `Department` model + `department` ForeignKey on `Student` |
| `studentApp/admin.py` | Imported and registered `Department` |
| `studentApp/migrations/0003_...py` | Auto-generated migration (create Department table + add FK column) |

---

## Expected Outcomes

- Admin panel shows **Departments** under Student App (new)
- Admin **Add Student** form has a **Department dropdown** to link a student to a department
- Deleting a department from admin automatically deletes all its students (CASCADE)
- Reverse access works: `department.students.all()` returns all students in that department
- Migration `0003_department_student_department` applied successfully
