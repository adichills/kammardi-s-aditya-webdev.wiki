![](https://github.com/adichills/kammardi-s-aditya-webdev/blob/master/News%20Graph%20UML.jpg)

1. There are three types of Users
* Admin
* Reader and
* Publisher
* There is a many to many relationship between a Reader and a Publisher.
2. Each user can have either one or no dashboard (Only Reader has a dashboard as of now).
3. Each dashboard can have one or more News Media associated with it .
4. Each News Media can have several articles associated with it.
5. An article can be associated with either a News Media or a Publisher.
6. Each article can have several comments associated with it.
7. Each comment has one user who is the author.