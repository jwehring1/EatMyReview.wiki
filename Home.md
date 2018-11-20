Welcome to the EatMyReview wiki!

## **Front-End Stuff**
The html code included in `GetMyReview/app/templates/site/menu.html` will be loaded onto every page. If you need to make changes to the top menu bar or page CSS, do it there.

Calling `{% user.review_set.all%}` inside the html pages will find all reviews that point to `user`. 

Put new html pages in app/templates/app/

## **Database stuff**

When you first start your Django instance, you'll need to initialize the database.

Run `python manage.py migrate`

* If that doesn't work, run `python manage.py makemigrations` then try migrating again.

**To load the data from reviews.json, run**
* `python manage.py shell`
* `exec(open('dbLoad.py').read())`

This will execute the converter in dbLoad.py. It converts the data in reviews.json to something that Django can use. *It should take awhile.*

## **How do I add functionality?**

You'll need to look at `GetMyReview/app/scripts.py` and `GetMyReview/app/views.py`

I set up an example script for sorting users by who has the most reviews. To add your own functions, you'll need to take three steps:
* Add the function to `scripts.py`
* Import it at the top of `views.py`
* Call it where you need it in `views.py`

## **Django 101**

Run the server using `python manage.py runserver` then visit `localhost:8000/app/` in your browser.

To view and edit the database in chrome:
* `python manage.py createsuperuser`
* enter whatever credentials you want
* start the server and visit localhost:8000/admin
* log in using those credentials

# EXAMPLES
**Create a user with user_id "asdf"**

`bob = User(user_id="asdf")`

**Create a review for that user**

`r = Review(user=bob, review_id="asdfsfsf", business_id="adfafafaf", stars=5, review_text="this place is gr8")`

**Find bob using his user_id**

`User.objects.filter(user_id="asdf")[0]`

**Get all of bob's reviews**

`bob.review_set.all()`

**print all user ids**

`for user in User.objects.all():`

`print(user.user_id)`

*For now* a full list of users can be found at localhost:8000/app/ 

If you want to know how to Django, start with the first tutorial below.

## **Tutorials:**
* Polling app: https://docs.djangoproject.com/en/2.1/intro/tutorial01/
* Creating pages: https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Home_page

## **Adding changes to Django SQL Database:**
* Change your models (in models.py).
* Run `python manage.py makemigrations` to create migrations for those changes
* Run `python manage.py migrate` to apply those changes to the database.