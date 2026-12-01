# ЛР8 – Модель данных без классов: запись Student как словарь, валидация и сериализация
## Задание А. Реализовать модель Student (models.py)
```py
from datetime import date
import re

STUDENT_FIELDS = ("fio", "birthdate", "group", "gpa")
GROUP = re.compile(r"[А-ЯЁ]+(?:-\d+){3}")
DATE = re.compile(r"\d{4}-\d{2}-\d{2}")
```
### validate_student
Функция проверяет словарь rec, при появлении ошибки кидает ValueError с расшифровкой самой ошибки.
```py
def validate_student(rec) -> None:
    """Валидация данных студента.
    """
    if not isinstance(rec, dict):
        raise TypeError("На входе должен быть словарь.")
    if set(rec.keys()) != set(STUDENT_FIELDS):
        raise ValueError("Неверные данные.")
    fio, birthdate, group, gpa = (rec[key] for key in STUDENT_FIELDS)
    
    if not isinstance(fio, str):
        raise TypeError("Неверный тип ФИО.")
    fio = fio.strip()
    if 2 <= len(fio.split()) <= 3:
        raise ValueError("Неверные данные в ФИО.")
    
    if not isinstance(birthdate, str):
        raise TypeError("Дата рождения должна быть строкой.")
    birthdate = birthdate.strip()
    if len(birthdate) == 0:
        raise ValueError("Пустая дата рождения.")
    if not DATE.fullmatch(birthdate):
        raise ValueError("Неверный формат даты рождения, должно быть YYYY-MM-DD.")
    try:
        b = date.fromisoformat(birthdate)
    except ValueError:
        raise ValueError("Дата не существует.")
    if b > date.today():
        raise ValueError('Дата рождения из будущего.')
   
    if not isinstance(group, str):
        raise TypeError("Неверный тип группы.")  
    group = group.strip()  
    if len(group)==0:
        raise ValueError("Пустая группа.")
    if not GROUP.fullmatch(group):
        raise ValueError("Неверная запись группы, должен быть например БИВТ-26-6-4.")

    try:
        gpa = float(gpa)
    except ValueError:
        raise ValueError(f"Неверный тип GPA.")
    gpa = float(gpa)
    if not (0.0 <= gpa <= 5.0):
        raise ValueError("Неправильное значение. Должно быть 0.0<=GPA<=5.0.")
```

### make_student
Создание словаря с данными студента: ФИО, дата рождения, группа, GPA.
```py
def make_student(fio, birthdate, group, gpa) -> dict:
    """Создание словаря с данными студента.
    """
    rec = {
        "fio": fio,
        "birthdate": birthdate,
        "group": group,
        "gpa": gpa}
    validate_student(rec)

    rec["fio"] = fio.strip()
    rec["birthdate"] = birthdate.strip()
    rec["group"] = group.strip()
    rec["gpa"] = float(gpa)
    return (rec)
```

### student_age
Вычисляет, сколько полных лет на дату today.
```py
def student_age(rec, today=None) -> int:
    """Полных лет на дату today.
    """
    b = date.fromisoformat(rec["birthdate"])
    today = today or date.today()
    if (today.month, today.day) >= (b.month, b.day):
        return today.year - b.year
    else:
        return today.year - b.year - 1
```

### student_to_dict
Создает копию записи для сериализации с валидированными данными.
```py
def student_to_dict(rec):
    """Копия записи для сериализации, данные валидированы.
    """
    validate_student(rec)
    return {
        "fio": rec["fio"],
        "birthdate": rec["birthdate"],
        "group": rec["group"],
        "gpa": rec["gpa"]
    }
```

### student_from_dict
Десериализация из словаря с валидацией.
```py
def student_from_dict(d):
    """Десериализация из словаря с валидацией.
    """    
    fio, birthdate, group, gpa = (d[key] for key in STUDENT_FIELDS)
    return make_student(fio, birthdate, group, gpa)
```

### format_student
Вывод данных.
```py
def format_student(rec):
    """Красивый вывод: Иванов И.И. БИВТ-26-6-1, 19 лет, GPA 4.30.
    """
    validate_student(rec)
    age = student_age(rec)

    fio = rec["fio"].split()
    surname = fio[0].capitalize()
    initials = ".".join(word[0].upper() for word in fio[1:]) + "."
    fio_new = f"{surname} {initials}"

    return f"{fio_new}, {rec['group']}, {age} лет, GPA {rec['gpa']:.2f}"
```

## Задание B. Реализовать модуль serialize.py
```py
import json
from pathlib import Path
from src.lib.io_helpers import ensure_parent_dir
from src.lab08.models import (
    make_student, 
    format_student,
    student_to_dict,
    student_from_dict
)
```

### students_to_json
Сохраняет список записей в JSON.
```py
def students_to_json(students, path):
    """Сохраняет список записей в JSON.
    """
    data = [student_to_dict(s) for s in students]

    json_file = Path(path)
    ensure_parent_dir(json_file)

    with open(json_file, "w", encoding = "utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
```
![че-то случилося приключилося](https://github.com/wtquu/python_labs/blob/main/images/lab08/ex01.png)

### students_from_json
Проверяет: существует ли json файл, есть ли данные, тип данных, проверяет данные студентов. Далее выводит пропущенные записи и записи с верными данными.
```py
def students_from_json(path) -> list[dict]:
    json_file = Path(path)

    if not json_file.exists():
        raise FileNotFoundError("Файл отсутствует.")
    if json_file.suffix.lower() != ".json":
        raise ValueError("Неверный тип файла, должен быть .json .")

    with open(json_file, "r", encoding="utf-8") as f:
        try:
            data = json.load(f)
        except json.JSONDecodeError:
            raise ValueError("Пустой JSON или неподдерживаемая структура.")
        
    if not data:
        raise ValueError("Пустой json файл.")
    if not isinstance(data,list):
        raise ValueError("Неверный тип данных.")

    students = []
    skipped = []
    for number, raw in enumerate(data, start = 1):
        if not isinstance(raw, dict):
            skipped.append((number, "не словарь"))
            continue  
        try:        
            students.append(student_from_dict(raw))
        except (ValueError, TypeError) as e:
            skipped.append((number, str(e)))

    if skipped:
        print(f"Пропущено записей: {len(skipped)} из {len(data)}")
        for number, reason in skipped:
            print(f"  №{number}: {reason}")
        
    return students
```
students_input:

![че-то случилося приключилося](https://github.com/wtquu/python_labs/blob/main/images/lab08/ex02.png)

students_bad:

![че-то случилося приключилося](https://github.com/wtquu/python_labs/blob/main/images/lab08/ex03.png)

Вывод:

![че-то случилося приключилося](https://github.com/wtquu/python_labs/blob/main/images/lab08/ex04.png)