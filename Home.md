Welcome to the EatMyReview wiki!

## **Front-End Stuff**
The html code included in `GetMyReview/app/templates/site/menu.html` will be loaded onto every page. If you need to make changes to the top menu bar or page CSS, do it there.

Calling `{% user.review_set.all%}` inside the html pages will find all reviews that point to `user`. 

## **Database stuff**

When you first start your Django instance, you'll need to initialize the database.

Run `python manage.py migrate`

* _If that doesn't work, run_ `python manage.py makemigrations`_, then try migrating again._

**To load the data from reviews.json, run**
* `python manage.py shell`
* `exec(open('dbLoad.py').read())`

This will execute the converter in dbLoad.py. It converts the data in reviews.json to something that Django can use. *It should take awhile.*

## **Django 101**

To view and edit the database in chrome:
* `python manage.py createsuperuser`
* enter whatever credentials you need
* start the server and visit localhost:8000/admin
* log in using those credentials

*For now* a full list of users can be found at localhost:8000/app/ 

Put new html pages in app/templates/app/

If you want to know how to Django, start with the first tutorial below.

## **Tutorials:**
* Polling app: https://docs.djangoproject.com/en/2.1/intro/tutorial01/
* Creating pages: https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Home_page

## **Adding changes to Django SQL Database:**
* Change your models (in models.py).
* Run `python manage.py makemigrations` to create migrations for those changes
* Run `python manage.py migrate` to apply those changes to the database.