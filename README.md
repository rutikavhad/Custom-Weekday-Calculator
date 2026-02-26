# 📅 Custom Weekday Calculator (Django Backend Logic)

A custom-built weekday calculator written in Python and used in a Django backend.
This project calculates the day of the week for any given date between 2001 – 2100 using self-designed logical mappings instead of Python’s built-in datetime library.

* 🚀 Features *

Custom year-key mapping (2001–2100)

Custom month-key calculation

No use of datetime module

Works with string inputs

Lightweight and fast

Easily integrable into Django views or APIs

# 🧠 How It Works

The logic is based on:

Year Key Mapping
Each year from 2001 to 2100 is assigned a predefined key (A–N).

Month Key Mapping
Each month has a numeric value depending on the year's key.

Final Day Calculation Formula

index = (date + month_key - 1) % 7 + 1

The result maps to:

Index	Day
1	Sunday
2	Monday
3	Tuesday
4	Wednesday
5	Thursday
6	Friday
7	Saturday

#  📂 Project Structure
```bash
project/
│
├── weekday_logic.py
├── README.md
⚙️ Functions Overview
months(mon)
```
Returns month abbreviation from numeric month input.

Example:
```bash
months('01')  # JAN
Month_key(num, key)
```
Returns numeric month key based on year key.

Example:
```bash
Month_key('01', 'A')
calend(date, key)
```
Calculates weekday using formula.

fullday(year, month, day)

Main function that returns full weekday name.

Example:
```bash
fullday('2026','02','07')
```
Output:
```bash
Date=07 2026 WeekDay Is : SATURDAY
```
🛠️ Usage in Django View

Example integration:

from .weekday_logic import fullday

def check_date(request):
    day = fullday('2026','02','07')
    return HttpResponse(day)
📌 Requirements

Python 3.x

Django (if integrating with web backend)

⚠️ Limitations

Works only between years 2001 – 2100

Input must be string format:

Year: '2026'

Month: '02'

Day: '07'

🔮 Future Improvements

👨‍💻 Author
Rutik
