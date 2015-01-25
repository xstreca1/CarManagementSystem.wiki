# Application description and goals:

Application for vehicle managment of imaginary business company. It provides information about every car available in company car park:

    * Brand
    * TypeName
    * Color
    * Body style
    * Number of seats
    * Year of manufacture     
    * Vehicle registration plate
    * Mileage
    * Category (Used to decide, if given employee is able to lend this car)
    * Emission standard
    
For every car, there is possibility to assign several types of service checks (Emission, Technical and Overall). For every type of service control, application provides this kind of information:

    * Type
    * Interval in months
    * Last performance
    * Next Performance
    * Decription
    * Car, to which is this controll assigned

It is not possible to lease car if it is already leased. Also, When cars mileage reaches level of 200000 km, it is not availible for lease no more.

Application is also able to manage eployees:

    * Employee is able to lease a car according to his status
    * Every employee's travel is recorded (when, number of kilometers, state of returned car..)
    * Application provides travel statistics of every employee (table with all users leases)

Employee statuses and availible cars:

    * CEO, MANAGER and SENIOR - All cars
    * JUNIOR - Car category B,C and D
    * INTERN - Car category C and D
    * JOZO - Only D category

User categories:

Employee:

    * Is able to log in and out
    * Is able to display information about vehicles (just available for him according to category)
    * Is able to lease car (not able to return, this can do anly admin)
    * Is able to see service controlls assigned to cars availible for him
    * Is able to display his own travels (table of his leases) 

Administrator:

    * Everything as employee +
    * Is able to manage employees and administrators (register new, delete, edit...)
    * Is able to return cars
    * Is able to manage vehicles (add new, delete, edit...)
    * Is able to manage service controls (assign controls to car and perform controlls)
    * Is able to display all service checks - they are sorted according to date of next planned check
    * Is able to display travel statistics of every empoyee
    * Is able to display complete travel statistics (table of all leases)

Admin (hard coded)

    * name: admin, password: admin
    * Everything as Administrator +
    * Not able to rent cars and display his travels   
