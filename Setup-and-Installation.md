# Setup & Installation

## Requirements
requirements.txt should always be kept up to date with any requirements for branch, this ensures implementation branch always has full and complete requirements.txt

- Python 3.x
- pip
- flask
- flask-sqlalchemy
- pytest
- Werkzeug
- rapidfuzz

## Installation
```shell
pip install -r requirements.txt
```

## Importing the food data
```shell
python import_food_data.py
```
This ensure the food data is imported into the sql database

## Running the App
```shell
flask --app flaskr run
```

## Running a Shell
```shell
flask --app flaskr shell
```
Here you can manually add entities to the database as well as clear the database
