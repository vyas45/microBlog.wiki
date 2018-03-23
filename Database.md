The database model looks like:

![](https://blog.miguelgrinberg.com/static/images/mega-tutorial/ch04-users-posts.png)


> 4 class User(db.Model):
  5     id = db.Column(db.Integer, primary_key=True)
  6     username = db.Column(db.String(64), index=True, unique=True)
  7     email = db.Column(db.String(120), index=True, unique=True)
  8     password_hash = db.Column(db.String(128))
  9     posts = db.relationship('Post', backref='author', lazy='dynamic')
 10
 11     def __repr__(self):
 12         return '<User {}>'.format(self.username)
 13
 14 class Post(db.Model):
 15     id = db.Column(db.Integer, primary_key=True)
 16     body = db.Column(db.String(140))
 17     timestamp = db.Column(db.DateTime, index=True, default=datetime.utcnow)
 18     user_id = db.Column(db.Integer, db.ForeignKey('user.id'))
 19
 20     def __repr__(self):
 21         return 'Post {}>'.format(self.body)> 