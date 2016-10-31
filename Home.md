Welcome to the events-calendar wiki!

## API CRC Card

![API](https://github.com/Advanced-Software-Engineering-Project/events-calendar/blob/master/wiki_images/API.png?raw=true)

## Favorites CRC Card
![Favorites](https://github.com/Advanced-Software-Engineering-Project/events-calendar/blob/master/wiki_images/favorites.png?raw=true)

## Ratings CRC Card
![Ratings](https://github.com/Advanced-Software-Engineering-Project/events-calendar/blob/master/wiki_images/rating.png?raw=true)

## Class Diagram 
![class diagram](https://github.com/Advanced-Software-Engineering-Project/events-calendar/blob/master/wiki_images/classdiagram.png?raw=true)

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