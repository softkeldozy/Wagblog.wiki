
## OUTREACHY!!
When you heard the word Open Source for the first time what was the first thought that came to your mind? For me a few months back, it was a magical collaboration on a grand scale.

It was a lot too to take in at the time, seeing how vast it was scoped and all the technicalities that gave it life.  At first, it was confusing how to go about it until a friend told me about Outreachy.  After much research about Outreachy and its involvement in Open Source,
I discovered software development has evolved over the years. And the benefits of being a contributor are many to say. 

With a reputable track record, the Outreachy Internship Program has proven to be a good platform for someone looking to give Open Source a go. 

## OPEN SOURCE TOOLS
Git, GitHub, GitLab and GitBucket are very popular tools needed for anyone seeking to be part of the Open Source community. 

## USING WAGTAIL
Setting up a Wagtail site for the first time was amazing. Wagtail provides flexibility for the customization and manipulation of components. Like any product or technology making a paradigm shift in its industry or market Wagtail is poised for greatness.

The flexibility Wagtail gives is very cool, allowing for much control and customization. Best suited for projects where control and flexibility matter. Would try it out on a new Blog project I'm working on and see how it goes.
Though Designed for developers (Python and Django stacks), a new user or developer coming from a different stack can jump right in with the right guide.

## YOUR VERY FIRST WAGTAIL WEBSITE
Running your first wagtail site necessitates several steps, commands, and dependencies. As part of the dependency, Wagtail supports Python versions 3.7, 3.8, 3.9, and 3.10. 

For handling images and PNG files Installing the `libjpeg` and `zlib` libraries is essential before installing Wagtail. [This can be done via the Python Pillow library](https://pillow.readthedocs.io/en/latest/installation.html#external-libraries)  

The steps for running your first wagtail site from you terminal are:

**For Windows Users**
1. Create your virtual enviroment 
   `$ python -m venv mysite\env`

2. Activate Your Virtual environment
    `$ mysite\env\Scripts\activate.`

**On GNU/Linuz or MAcOS(bash)**
   Create your virtual environment
    `$ python3 -m venv mysite/env`

3. Activate your environment
    `$ source mysite/env/bin/activate`
4. Install Wagtail
  `$ pip install wagtail`
5. Generate your site
  `$ wagtail start mysite mysite`
6. Install project dependency
  ` $ cd mysite`
  `$ pip install -r requirements.txt`
7. Create the Database
   `$ python manage.py migrate`
8. Create an Admin user
   `$ python manage.py createsuperuser`
9. Start the Server
   `$ python manage.py runserver`

Go to the default address given on your terminal, should look like this `http://127.0.0.1:8000`.
With a successful setup, `http://127.0.0.1:8000` should produce the welcome page which should look like this

![image](https://user-images.githubusercontent.com/109701479/197493495-433a5edb-a557-4b2a-baf5-fbafeb22fe7a.png)

Welcome to your first Wagtail site.


