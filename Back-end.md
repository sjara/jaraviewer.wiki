This is a communication module, which will transfer the data between modules.

Related modules:
* Front-end: Home-page, Modify-subject-page, Plot-page.
* Data: Jaratoolbox: data-loading.
* Plot: Plot-generating.
* File system: files for storing important data.

Library:
* os: For system call.
* numpy: Regular python library.
* flask: Library for Flask.
* jinja2(optional): Path setting system.
* datetime: Date format library.
* time: System time library.
* sys: Regular system library.
* shutil: Shell command library, for moving files.
* jaratoolbox: For loading data.

Related files:
"jaraviewerapp.py": Main file to run flask.
"backend.py": Detailed functions and methods.

Structure:
![](https://drive.google.com/file/d/0B_HIffBcJGD3RzRwclJqSWZEcVk/view?usp=sharing)

Data:
Subjects: settings.SUBJECT_PATH
Profile: settings.SAVE_PROFILE

Input ---- front-end:
* A form including the data of selected subjects, date, plot-types, column numbers.
* A string for adding/deleting subjects.
* An index number for deleting profiles.

Output ---- plotting library:
A dictionary containing: Plot-type, file-name, behavior-data.

Possible change:
* "static_group_width": Space for displaying group name for static plot
* "static_ima_width": Space for displaying image for static plot
* "dynamic_img_height": Height for displaying image for dynamic plot
* "dynamic_img_width": Width for displaying image for dynamic plot

About Flask:
Flask is a good tool which can run in Python code. With flask, our program can keep running on the server, so that it can support every operations from the front-end.
