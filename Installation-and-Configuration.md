# Installation Guide
1.Git clone application
```python
git clone https://github.com/Napoldej/ku-polls.git

```

2.Create Virtual Environment
``` python
python -m venv env
```

3.Download the requirement package for running this application
```python
pip install -r requirements.txt
```

4.Run migrations
```
python manage.py migrate
```
5.Download data
```
python manage.py loaddata data/polls.json
```

6.Run test
```
python manage.py test
```
