# How To Make a Login Page in Python?

In this article, we’re going to learn **How To Make a Login Page in Python.**
Python’s usage is presently taking the web development scene by the usage of the storm, growing every year.

This Login Page project system is a simple GUI-based application and this was created by using Python and Mysql Database files. It used the Tkinter module for the Graphical User Interface.

As a beginner, it is easy to Python and would no longer require as many dependencies that you want to download separately. Python gives the TKinter toolkit to increase graphical user interface packages.

## About Login Page in Python

In this, we will create a graphical user interface. You may expand any graphical user interface packages easily by just learning. 

So without wasting your time, let’s start our Python graphical user interface Login tutorial.

Remember in order for you to acquire the idea of **how to make a Login Page in Python with MySql Database with Source Code**. 

Please follow all the given instructions below without skipping any step.

By the way, if you are new to Python programming and don’t know what Python IDE to use, I have here a list of the **[Best Python IDE for Windows, Linux, and Mac OS](https://itsourcecode.com/blogs/best-python-ide-for-windows-2021/)** that will suit you.

## How To Make a Login Page in Python?

1. **Create a Project Name**

First step open the PyCharm IDE and click “File” and select “New Project” and then create a project name after that click the “create” button.

2. **Create a Python File**

In the second step after creating a project name, “right” click the project name and then click “New.” After that choose “Python File”.

<img width="1366" height="728" alt="image" src="https://github.com/user-attachments/assets/f92d1244-de78-432b-bdd2-3591c2335afd" />

3. **Name the Python File**

The third step after choosing Python File name the file “Login-System” and then click “Enter”.Name the python file in login in python

4. **Creating a File name in the Login Page**

Now you can start coding, you are free to copy the code that is being provided below(Python Language with Source Code for Login Page with MySql Database).

## Code Explanations
1. **Importing Tkinter Function**

#### What does import tkinter do in Python?

Tkinter is the standard GUI library for Python. Python when combined with Tkinter provides a fast and easy way to create GUI applications. 

Tkinter provides a powerful object-oriented interface to the Tk GUI toolkit

```
from tkinter import *
```

In the code above, which is for importing tkinter just write one line of code.

2. **Importing the mysql connector**

#### What is MySQL connector in Python?

MySQL Connector/Python enables Python programs to access MySQL databases, using an API that is compliant with the Python Database API Specification v2. 0 (PEP 249).

It is written in pure Python and does not have any dependencies except for the Python Standard Library.

```
import mysql.connector
```

In the code above, which is for importing mysql connector just write one line of code.

3. **Connecting to the Database**

In the code below, which is for the connection to the mysql database.

```
connectiondb = mysql.connector.connect(host="localhost",user="root",passwd="",database="logindb")
cursordb = connectiondb.cursor()
```

4. **Designing the main window**

So first of all you have to design the main display. This display screen has two buttons Login and exit. 

So let’s see the way to put into effect this.

(Python Language with Source Code for Login Page with MySql Database)

```
def main_display():
global root
root = Tk()
root.config(bg="white")
root.title("Log-IN Portal")
root.geometry("1400x750")
Label(root,text='Welcome to Log In', bd=20, font=('arial', 20, 'bold'), relief="groove", fg="white",
bg="blue",width=300).pack()
Label(root,text="").pack()
Button(root,text='Log In', height="1",width="20", bd=8, font=('arial', 12, 'bold'), relief="groove", fg="white",
bg="blue",command=login).pack()
Label(root,text="").pack()
Button(root,text='Exit', height="1",width="20", bd=8, font=('arial', 12, 'bold'), relief="groove", fg="white",
bg="blue",command=Exit).pack()
Label(root,text="").pack()

main_display()
```

* You can also minimize or maximize the design of the main screen window as in line with your choice and make it extra attractive.
* When the above code is executed, let’s see the output of this code. (Python Language with Source Code for Login Page with MySql Database)

### Output:

<img width="502" height="414" alt="image" src="https://github.com/user-attachments/assets/5781a61b-5aa1-48a5-89df-77eacd3b74da" />


5. **Designing a new window for login**

Now we ought to implement a login process. So for this, first of all, we should layout a login window. It is equal as the sign-in window however it has a few changes.

```
def login():
global root2
root2 = Toplevel(root)
root2.title("Account Login")
root2.geometry("1400x750")
root2.config(bg="white")

global username_verification
global password_verification
Label(root2, text='Log In', bd=5,font=('arial', 12, 'bold'), relief="groove", fg="white",
bg="blue",width=300).pack()
username_verification = StringVar()
password_verification = StringVar()
Label(root2, text="").pack()
Label(root2, text="Username :", fg="black", font=('arial', 12, 'bold')).pack()
Entry(root2, textvariable=username_verification).pack()
Label(root2, text="").pack()
Label(root2, text="Password :", fg="black", font=('arial', 12, 'bold')).pack()
Entry(root2, textvariable=password_verification, show="*").pack()
Label(root2, text="").pack()
Button(root2, text="Login", bg="blue", fg='white', relief="groove", font=('arial', 12, 'bold'),command=login_verification).pack()
Label(root2, text="")
```
* And now we will sooner or later take a look at our login process. So fill in the username and password area in sign-in form and press the login button.
* When the above code is executed, it produces the following result below.

### Output:

<img width="452" height="305" alt="image" src="https://github.com/user-attachments/assets/2cbd75e7-e41c-47ff-82e9-321a5a82dccf" />

### 📌 Here's the full documentation for the [Login Page in Python](https://itsourcecode.com/free-projects/python-projects/how-to-make-a-login-page-in-python/)

### Related Articles:

* **[Login Page in Javascript](https://itsourcecode.com/free-projects/jsprojects/login-page-in-javascript-with-source-code/)**
* **[Login Page or Form in CodeIgniter With MySQL](https://itsourcecode.com/free-projects/php-project/login-page-in-codeigniter-with-database/)**
* **[Login Page in PHP with MySQL](https://itsourcecode.com/free-projects/php-project/secure-login-page-using-phpmysql/)**
* **[Login Page in Android Studio](https://itsourcecode.com/android-projects/login-page-in-android-studio-source-code/)**
* **[Login Page in ASP.net MVC with Database](https://itsourcecode.com/free-projects/asp/how-to-create-login-page-in-asp-net-mvc-with-database/)**
