# DjangoProject
***
   **[[РУССКИЙ|DOCUMENTATION (RUS)]]**
***
Hello and welcome on board of "DjangoProject" ship! 
It's just a study project. Nothing really special. Represents simple blog with basic functions and pretty bad design. 
As you may have already guessed, this project's aim is to represent the possibilities of Django web-framework for Python. That it's easy in use and that it can be used by people without proper experience for creating something that will work and even amaze somebody. Now let's take a closer look to the project and discuss its functionality. 

## Functionality:

* **Displaying of posts**:
Everyone can see posted posts (sounds weird). 
* **System of authentication**:
On this site all can see a list of posts and every post separately, but not all can interact with them, only authenticated person can. But, unfortunately, because this project was designed as diary-type for only one person, so that there is no need for registration. So that we have log in and log out functions. So, all functions below will be described only for authorized user (superuser). 
* **Creating new posts**:
Authenticated user can create new posts. 
* **Editing published posts**: 
Authenticated user can edit published posts.
* **Deleting published posts**:
Authenticated user can delete published posts. 

## Project structure: 
Django Project consists of "mysite" project, which includes:
* **manage.py**: 
command-line utility that lets you interact with this Django project.
* **mysite/**: 
actual Python package for project.
* **mysite/settings.py**: 
configuration for project.
* **mysite/urls.py**: 
URL declarations for project.
* **\_\_init\_\_.py**:
empty file that tells Python that this directory is a Python package.
* **blog/**:
only application in this project.  
* **blog/models.py**:
file where are defined all objects called "models".
* **blog/admin.py**:
file for working with admin panel.
* **blog/views.py**:
used for rendering request and creating template, connects models and templates.
* **blog/forms.py**:
ModelForm for Post model.

##Post model:

It's a blog post model, Django model, called "Post". 
It's defined in "models.py".

It has 5 field:
* **author**: 
connects with another models (builtin User).
* **title**:
text with limited numbers of characters.
* **text**:
unlimited text.
* **created_date**:
date when the post was created.
* **published_date**:
date when post was published. 

Also it has 2 methods:
* **publish**:
method for publishing the post.
* **\_\_str\_\_**:
method which returns string with a title, for better representation of the object.

##Views: 

Now, let's take a look at existing views: 

* **post_list**:
creates var for queryset of published posts sorted by published_date (new is on top) to use in template.
* **post_detail**:
gets the object by primary key (pk) or return 404 error.

Next views are wrapped in decorators _@login_required_ (built in):
* **post_new**:
creates a new Post form and pass it to the template. 
* **post_edit**:
allows to edit published posts by pk.
* **post_draft_list**:
creates var for queryset of UNpublished posts sorted by created_date (old is on top) to use in template.
* **post_publish**:
publish posts by pk, if it's not published.
* **post_remove**:
deletes posts by pk.

Also we use builtin views _login_ and _logout_.

## Design: 

### HTML:
As for design, it's not complete and not optimized. 
There are several templates in blog application for generating html pages: 
* **base**:
part that common for all pages (all below extend it "block content").
* **post_detail**: 
displays separate post. 
* **post_draft_list**:
displays draft posts (without published date).
* **post_edit**:
contains form for editing the post.
* **post_list**:
displays all posts.
* **login**:
contains login form.

###CSS:
As for css, I used (replace "_com" with ".com"):
* maxcdn.bootstrapcdn_com/bootstrap/3.2.0/css/**bootstrap.min.css** 
* maxcdn.bootstrapcdn_com/bootstrap/3.2.0/css/**bootstrap-theme.min.css**
* **blog** (my crutches to make it more acceptable)

Where the first and the second are from getbootstrap_com, so that for correct display you must have Internet connection. 

