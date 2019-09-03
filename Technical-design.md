# Introduction
This document describes the technical design of the web application _StudX_. _StudX_ will be use in real-time; need a relatively high degree of security and concurrency of user is to take in consideration. The global design should be as generic and flexible as possible to fit client's needs without adapting much the code. The backend of the application is written in python, the data are organized and stored in a MySQL database and javascript is used for front-end when needed. 
Interaction with database should only be allowed after authentication by the user. 

## Definitions, acronyms and abbreviations
## References 
## Overview 

# System design
## Naming conventions
## Programming standards
## Software development tools
## Outstanding issues

# Component description
## Student module
![Student_module](https://user-images.githubusercontent.com/6607633/64019652-0b4d6100-cb30-11e9-9b04-7b35fd8795a9.png)

## Schedule module
![Schedule_module](https://user-images.githubusercontent.com/6607633/64019682-21f3b800-cb30-11e9-8a82-26d4fb9a7de5.png)

## Configuration module
![Configure_module](https://user-images.githubusercontent.com/6607633/64019715-3041d400-cb30-11e9-8133-fba263a4cb6b.png)

## System module
![System_module](https://user-images.githubusercontent.com/6607633/64019740-4059b380-cb30-11e9-8256-f52ed956a31d.png)

## User module
![User_module](https://user-images.githubusercontent.com/6607633/64019771-549db080-cb30-11e9-801e-d43bd5c59c03.png)

Full model document: [StudX_DB_model](https://github.com/ghrimx/StudX/blob/master/docs/StudX_DB_model.mwb)