When you heard the word Open Source for the first time what was the first thought that came to your mind? For me a few months back, it was a magical collaboration on a grand scale.

## OPEN SOURCE AND OUTREACHY
It was a lot to take in at the time, given how vast it was and all the technicalities that gave it life. It was unclear how to proceed until a friend told me about Outreachy. I discovered that software development has evolved over time after much research. And the advantages of contributing are many. 

With a reputable track record, the Outreachy Internship Program has proven to be a good platform for someone looking to give Open Source a go. 

## OPEN SOURCE TOOLS
Git, GitHub, GitLab, and GitBucket are top-rated tools needed for anyone seeking to be part of the Open Source community.
Of all tools listed, I've been practicing with Git and GitHub for some time now. My first commit to a repository was for a personal web project of mine some months ago.
I'm now putting what I've learned so far to use for an Open Source project called Wagtail, and it's been a lot of fun.

## USING WAGTAIL
It was incredible to set up a Wagtail site for the first time. Wagtail allows for the customization and manipulation of components.
Wagtail's flexibility is fantastic, allowing for a great deal of control and customization. Ideal for projects requiring control and flexibility. I'd like to test it out on a new blog project I'm working on and see how it goes
Though Designed for developers (Python and Django stacks), a new user or developer from a different stack, can jump right in with the right guide.

## YOUR VERY FIRST WAGTAIL WEBSITE
Running your first wagtail site necessitates several steps, commands, and dependencies. As part of the dependency, Wagtail supports Python versions 3.7, 3.8, 3.9, and 3.10. 

For handling images and PNG files Installing the `libjpeg` and `zlib` libraries are essential before installing Wagtail. [This can be done via the Python Pillow library](https://pillow.readthedocs.io/en/latest/installation.html#external-libraries)  

The steps for running your first wagtail site from your terminal are:

**For Windows Users**
1. Create your virtual environment 
   `$ python -m venv mysite\env`

2. Activate Your Virtual environment
    `$ mysite\env\Scripts\activate.`

**On GNU/Linuz or MAcOS(bash)**
   Create your virtual environment
    `$ python3 -m venv mysite/env`
   Activate your environment
    `$ source mysite/env/bin/activate`

3. Install Wagtail
  `$ pip install wagtail`
4. Generate your site
  `$ wagtail start mysite mysite`
5. Install project dependency
  ` $ cd mysite`
  `$ pip install -r requirements.txt`
6. Create the Database
   `$ python manage.py migrate`
7. Create an Admin user
   `$ python manage.py createsuperuser`
8. Start the Server
   `$ python manage.py runserver`

Go to the default address given on your terminal, should look like this `http://127.0.0.1:8000`.
With a successful setup, `http://127.0.0.1:8000` should produce the welcome page which should look like this

![image](https://user-images.githubusercontent.com/109701479/197493495-433a5edb-a557-4b2a-baf5-fbafeb22fe7a.png)

Welcome to your first Wagtail site.


