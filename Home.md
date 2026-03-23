Welcome to the 2850-Healthy-Eating-Project wiki!

Here you can find the documentation for our project, including:
- Meeting & Retrospective Notes
- Personas
- Job/User Stories
- Design & Planning Documents
- Database & Class Diagrams

## Github Usage

Main - always stable, only sprints merged with it
Implementation Branch - always stable, merge smaller feature branches with it

## Starting with the web app

```shell
pip install 'requirements.txt'
flask --app flaskr shell
>>> from flaskr import db
>>> from flaskr.models import Subscriber
>>> new_subscriber = Subscriber.create_new_subscriber(
        'john.doe@example.com',
        'John Doe',
        '123 Main St',
        'hashed_password',
        'Male',
         date(1990, 1, 1),
         180.0,
         75.0   
    )
>>> db.session.add(new_subscriber)
>>> db.session.commit()
```