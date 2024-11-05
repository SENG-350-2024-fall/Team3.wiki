1. Model-View-Template (MVT) Pattern 

This pattern separates the application into three main components: Model, View, and Template. This way it is easier to organize the project and work around it quite simply. In our project, this was done mainly because we picked Django to build this project on. In Django, this is exactly how projects are organized. In our models.py we have all the data and business logic, in views.py we handle the UI and presentation logic, and in our Template folder, all the HTML templates and structure of the website are there.

2. Decorator Pattern

The Decorator Pattern allows us to add behavior to existent objects, dynamically, while not affecting the behavior of other objects from the same class. In our project, this can be seen whenever we use @login_required, as an authentication check.

3. Form-View Pattern

The FV Pattern provides a way to handle forms in a more structured way.

4. Observer Pattern

The Observer Pattern is used to implement event-driven systems, in which events are key for the functionality of the system, and need to trigger something to happen and notify another entity. 

5. Factory Pattern

The Factory Pattern provides a way to create objects without specifying the exact class of the object being created. This way this object's class can vary based on certain behaviors or conditions.