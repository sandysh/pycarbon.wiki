# MomentPy – Python Date/Time Manipulation Library

`MomentPy` is a **Carbon-like datetime library for Python** inspired by Laravel’s Carbon. It provides **easy-to-use, readable methods** for date/time manipulation, including **timezones, human-readable differences, and start/end of day/week/month/year/quarter**.

---

## 🛠️ Features

- Inspired by **Laravel Carbon**  
- Full **timezone support**  
- Start/End of **day, week, month, year, quarter**  
- Relative weekdays: `next`, `previous`, `next_or_same`, `previous_or_same`  
- Add/Subtract days, hours, minutes  
- Human-friendly differences: `diff_for_humans()`  
- Fully compatible with Python `datetime`  

---

## 📦 Installation

```bash
pip install momentpy
```

Or locally:

```bash
git clone https://github.com/sandysh/pycarbon.git
cd pycarbon
pip install .
```

---

## ⚡ Getting Started

```python
from momentpy import Moment

# Create a datetime object
now = Moment.now("UTC")
print("Now:", now)

# Start of day
print("Start of day:", now.start_of_day())

# End of month
print("End of month:", now.end_of_month())

# Start and end of quarter
print("Start of quarter:", now.start_of_quarter())
print("End of quarter:", now.end_of_quarter())

# Human-readable difference
dt = Moment.parse("2025-01-01 12:00:00")
print("Difference:", dt.diff_for_humans(now))
```

---

## 🕰️ Static Constructors

| Method | Description |
|--------|-------------|
| `Moment.now(tz=None)` | Returns current datetime |
| `Moment.today(tz=None)` | Returns today at 00:00 |
| `Moment.yesterday(tz=None)` | Returns yesterday at 00:00 |
| `Moment.tomorrow(tz=None)` | Returns tomorrow at 00:00 |
| `Moment.parse(date_str, fmt="%Y-%m-%d %H:%M:%S", tz=None)` | Parse string into Moment object |
| `Moment.from_datetime(dt)` | Converts Python datetime object into Moment |

---

## 🗓️ Day / Week / Month / Year / Quarter Methods

| Method | Description |
|--------|-------------|
| `start_of_day()` | Start of day (00:00:00) |
| `end_of_day()` | End of day (23:59:59.999999) |
| `start_of_week(week_start="monday")` | Start of week |
| `end_of_week(week_start="monday")` | End of week |
| `start_of_month()` | First day of month |
| `end_of_month()` | Last day of month |
| `start_of_year()` | First day of year |
| `end_of_year()` | Last day of year |
| `start_of_quarter()` | First day of quarter |
| `end_of_quarter()` | Last day of quarter |

---

## 📅 Relative Weekday Methods

| Method | Description |
|--------|-------------|
| `next(weekday)` | Returns next specified weekday |
| `previous(weekday)` | Returns previous specified weekday |
| `next_or_same(weekday)` | Returns next or same specified weekday |
| `previous_or_same(weekday)` | Returns previous or same specified weekday |

---

## ➕ Add/Subtract Time

```python
dt = Moment.now()
dt.add_days(5)
dt.sub_days(3)
dt.add_hours(2)
dt.sub_hours(1)
dt.add_minutes(15)
dt.sub_minutes(10)
```

---

## 🔄 Comparison Methods

| Method | Description |
|--------|-------------|
| `is_future()` | True if in the future |
| `is_past()` | True if in the past |
| `is_today()` | True if today |
| `is_yesterday()` | True if yesterday |
| `is_tomorrow()` | True if tomorrow |

---

## 🕒 Human-readable Differences

```python
dt1 = Moment.parse("2025-09-04 12:00:00")
dt2 = Moment.now()
print(dt1.diff_for_humans(dt2))  # "in 3 days", "2 hours ago", etc.
```

---

## 🔗 Useful Links

- **GitHub Repository:** [https://github.com/sandysh/pycarbon](https://github.com/sandysh/pycarbon)  
- **PyPI:** `pip install momentpy`  

---

## 🏷️ GitHub Topics

`python`, `datetime`, `laravel-carbon`, `timezone`, `moment`, `date manipulation`, `human-readable`
