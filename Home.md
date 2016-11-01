Welcome to the events-calendar wiki!

## CRC Cards


## Class Diagram 

```python
class Event():
    id = db.Column(db.Text, primary_key=True)
    datetime = db.Column(db.String(30))
    location = db.Column(db.String(100))
    group = db.Column(db.String(100))
    title = db.Column(db.String(100))
    group_url = db.Column(db.Text)
    photo_url = db.Column(db.Text)
    rating = db.Column(db.Integer)
    favorite = db.Column(db.Integer)
```