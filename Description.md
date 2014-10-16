# Application description and goals:

Application for vehicle managment of imaginary business company. It provides information about every car available in company car park:

    * Brand
    * TypeName
    * Color
    * Body style
    * Number of seats
    * Year of manufacture
    * Type of engine
    * Engine power
    * Engine volume
    * Gas consumption
    * Transmission
    * Vehicle registration plate
    * Mileage
    * Category (Used to decide, if given employee is able to lend this car)
    * Emission standard
    
For every car, there is possibility to assign several types of service checks (for example engine control, brakes control, emission control, insurance...). For every type of service control, application provides this kind of information:

    * Was this control performed?
    * If yes, when?
    * When will be the next control performed?
    * Which car is this control assigned to?

Application is also able to manage eployees:

    * Employee is able to lease a car according to his status
    * Every employee's travel is recorded (where and when, number of kilometers..)
    * Application provides travel statistics of every employee (number of trips, number of kilometers, etc..)

User categories:

Employee:

    * Is able to log in and out
    * Is able to display information about vehicles (every car, or just available for him)
    * Is able to send request for car rent (to administrator)
    * Is able to display his own travel statistics for some period

Administrator:

    * Everything as employee +
    * Is able to manage employees (register new, delete, edit...)
    * Is able to accept or reject requests for car rent
    * Is able to display travel statistics of every empoyee for some period
    * Is able to display complete travel statistics for some period

Car Guy

    * Everything as employee +
    * Is able to manage vehicles (add new, delete, edit...)
    * Is able to manage service controls (add new types, assign some type of control to some car)
    * Recieves notifications about upcoming controls
