# happyhacking-django-2019

Practice code and daily notes from the Happy Hacking bootcamp (2019.10.21–11.15, 20 days), where I learned Python, Flask and Django.
In the final week's ideathon, our team Sajamae (사자매) built a drug warning service: [medignore](https://github.com/hsyun89/medignore).

## Folders

| Folder | Contents |
|---|---|
| `Day_02/`, `python/` | Python basics (data types, functions, classes), web scraping (KOSPI, Bitcoin prices) |
| `Day_03/`, `Day_04/` | Flask routing and templates, Telegram chatbot webhook (ngrok), lotto and Papago exercises |
| `DJANGO_BASIC/` | Getting started with Django: templates (DTL), GET/POST, template inheritance |
| `DJANGO_BLOG/` | CRUD, 1:N comments, image upload, a "past life job" app, student and movie exercises |
| `DJANGO_MOVIE/` | 1:N exercise: genres, movies, ratings |
| `MYFORM/` | Django Form, ModelForm |
| `MODELRELATION/` | 1:N and M:N relations (doctors, patients, appointments) |
| `MOVIE_RATING/`, `PJT02/` | Combined exercise with ModelForm, 1:N and authentication (movie ratings) |

## Daily log

### [D01] 191021 INTRO
- Introduction to Happy Hacking
- Course schedule
- Python refresher

### [D02] 191022

- Python data types (list, dict)
- Python functions
- Python web scraping
- Python classes

### [D03] 191023

- Web Bootstrap
- Installing Flask
- Flask variable routing, render_template
- Flask Telegram request/response

### [D04] 191024

- Flask chatbot request/response
- Flask chatbot webhook / ngrok
- Flask exercises (lotto, Papago)
- Django intro
- Django startproject
- Django DTL
- Django TV type exercises (lotto, artii)

### [D05] 191025 - First ideathon

### [D06] 191028

- Django review
  - Resetting the virtual environment
  - Django startproject
  - Django render / variable routing

### [D07] 191029

- Django GET / POST
- Django template namespace
- Django template inheritance
  - Django Papago translation exercise

### [D08] 191030

- Databases (RDBMS)
- ORM (object-relational mapping)
- Django shell
- Django Admin
- Django CR

### [D09] 191031

- Django CRUD
- Django RESTful (Create/Update)
- Delete (POST)
- Django CRUD exercise: "past life job" app

### [D10] 191101

- Django CRUD combined exercise (Movie app)

### [D11] 191104

- Django 1:N intro
  - comment_create
  - comment_delete

### [D12] 191105

- Django static image upload
- Django media image upload
  - Resized image upload (OSError on Win7; Win10 or Mac recommended)

### [D13] 191106

- Django 1:N exercise (Genre/Movie/Score)
- Favicon
- Django Form
  - get_object_or_404

### [D14] 191107

- Preparing for the second ideathon

### [D15] 191108 - Second ideathon

- GoldenHour (real-time ER bed availability)
- **Sajamae (drug warning information service): our team** → [medignore](https://github.com/hsyun89/medignore)
- Our Kitchen (shared kitchen platform)
- 5인용 ("It's dangerous outside")

### [D16] 191111

- Walkthrough of the Django 1:N exercise
- Django form class review
- Django ModelForm
  - request.resolver_match.url_name
  - bootstrap_form

### [D17] 191112

- Django ModelForm review
- Django authentication
  - Sign-up / Login / Logout / Quit

### [D18] 191113

- Web page design (Bootstrap)
- Django authentication
  - Edit / Password
  - template: auth_form
  - Model: article.user

### [D19] 191114

- Django authentication
  - comment.user
- Django model relations
  - 1:N (Article:Comment / User:Article / User:Comment)
  - M:N (User:Article [Like] / User:User [Following/Follower]) logic

### [D20] 191115

- Django ModelForm, 1:N, auth combined exercise (Movie / Rating)
