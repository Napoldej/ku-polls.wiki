# Installation Guide
Git clone application
```python
git clone https://github.com/Napoldej/ku-polls.git

```

Create Virtual Environment
``` python
python -m venv env
```

Download the requirement package for running this application
```python
pip install -r requirements.txt
```

Run migrations
```
python manage.py migrate
```
Download data
```
python manage.py loaddata data/polls.json
```