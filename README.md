# Study Information Assistance

Study Information Assistance is a student study assistant. Since course information on the school OLE system is scattered and complicated, this project simplifies the workflow, 
supports personalised management and intuitive visualisation. Students can view and organise their courses, manage to‑do items, arrange weekly timetables and get suggestions for GEN courses in one place.


After login, a student can manage courses, a to-do list, and a weekly timetable, ask for a GEN course suggestion, and view a personal study overview.

The program reads one input file and writes one output file. The output file has the same record format as the input file, so it can be used as the input file next time.

The work is original. 

## Login

The program starts at the login menu.

| Choice | Action |
| --- | --- |
| 1 | Create an account |
| 2 | Log in |
| 3 | Log out |
| 4 | Exit |

This program is a simple login and logout system. 
It displays a menu with four options: 「Create account」, 「Log in」, 「Log out」, and 「Exit」.

When the program starts, it reads the existing username and password saved in a text file named ‘users.txt’. When someone creates an account, the program will make sure the username does not already exists in the file and also that none of the fields is left empty and creates a new account and adds the file without deleting any existing account.

For login, the user must type user name and password. If the user name entered correct the system will grant access.
Logging out sets the login status to logged out. 

The menu continues after logging in and out until the user opts to exit.

Sample account in the supplied input file:


    Username: DANI
    Password: 12345


## Main menu


    Course Information Inquiry(1)
    To-do list(2)
    Timetable(3)
    GEN Subject Suggestion(4)
    Personal Data Overview(5)


Any other input saves the current data and exits.


## 1. Course information

Commands: `a` add, `r` remove, `s` search, `q` quit.

This place can store all the courses you have learnt in the collage.

Adding a course asks for the course code, name, term, professor, and status. 

The course info you can see,

    IT1020SEF  Computer fundamental  3 credit  1000 level  2026Autumn  Dani  In progress  Note

You can remove any of the record.

If there are too many records, you can search by **code** or search by **keyword**. 

## 2. To-do list

Commands: `a` add, `r` remove, `q` quit.

A new item needs a date **(`YYYY-MM-DD`)**, a **description**, and **a class name**. Items are sorted and shown from the earliest date. An item whose date is today is printed in _red_ color. An item whose date is already past is removed and is not written back to the output file.

If one day has several items, removal asks for the item number. 

## 3. Timetable

The weekly table uses seven days as columns. There are two type of cells. A course cell shows the course name. A personal task cell shows the task title. 

If two items overlap, both stay in the cell and are shown in _red_ color.

When a new course has added, the program will ask for the time, save it after showing the table:

Input rules:
- day: `0` Sunday through `6` Saturday
- start and end time: `HH:MM`, and the end must be later than the start

Menu:

| Choice | Action |
| --- | --- |
| 1 | Add a personal task |
| 2 | List courses and tasks |
| 3 | Change a course time |
| 0 | Exit |


## 4. GEN subject suggestion

Choose a college, course level, and language. Courses from the matched college will be selected. The program lists the matches and picks one of them at random. 
The list can be saved to `gen_recommendations.txt`.

## 5. Personal data overview

Shows the course count, total credits, credits by term, and counts by status. A term below 12 credits or above 18 credits is marked. 
Choosing `e` writes `overview_<username>.txt`. Choosing `q` returns to the main menu.

## Record format

Each record is one line. Fields are separated by `|`.


    U|username|password
    C|username|code|title|term|professor|status|remark
    T|username|YYYY-MM-DD|thing|class_name
    A|username|course_code|day|start-end
    A|username|personal|title|day|start-end


Note: `day` is `0` to `6`. 
      A personal task uses `personal` in the course_code field.

Example:


    U|Kevin|12345qwert
    C|Kevin|IT1020SEF|Computer Fundamental|2026Autumn|Danni|In Progress|no
    A|Kevin|IT1020SEF|5|16:00-17:50
    A|Kevin|personal|Group meeting|5|12:00-14:00
    T|Kevin|2026-12-20|French presentation|Explore french culture


## Saving

`Course_info`, `to-do`, and `timetable` changes are written to `output.txt` when you leave the main menu with an input other than 1 to 5.  The output file contains the accounts, courses, to-do items, and time, and can be used as the next input file:

    python3 prog.py output.txt xxx.txt    

## Test case

1. `python main.py input.txt output.txt`.
2. Select `2`, then log in as `Kevin` / `12345`.    (The account has already been created for testing)
3. Select `1`, then `a`, and add a course information. 
4. Select `2`, then `a`, and add a to-do item dated today. 
5. Select `3`. Enter a day and time for the new added course. Add a personal task in the same day and overlapping time. The two names will both appear in red.
6. Select `4` ,then 3 ,then 4, you will get program recommendation. 
7. Select `5` and check the course count and credits. 
8. Enter `q` at the main menu to save and exit.
9. Run the program again with `output.txt` as the input file. The course_info, to-do item, and timetable times should still be there.



## Workflow
**WANG Ziwen 14635446**

Build up the overall code structure

Feature 1 -> Course information `def courseinfo_function()`

Design the input/output file and make functions to read/write data with them for every related features.

Merge all the code and debug.

Write the README.md file.


**Tse Tsz Chun 14103466**

Design and establish the `login system`


**Li Jinghao 14412816**

Feature 2 -> To-do List `def time_function()`


**Chen Aiden 14635471**

Feature 3 -> Time table `def timetable_function()`


**Hu NokTung 14623632**

Feature 4 -> GEN subject suggestion `def gen_function()`


**Chu Long Siu Andy 13875014**

Feature 5 -> Personal data overview `def overview_function()`
