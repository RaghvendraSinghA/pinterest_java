pinterest/
│
├── src/
│   ├── main/
│   │   ├── java/com/pinterest/
│   │   │
│   │   │   ├── PinterestApplication.java
│   │   │   │
│   │   │   ├── account/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── board/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── pin/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   └── dto/
│   │   │   │
│   │   │   ├── home/
│   │   │   ├── notification/
│   │   │   ├── search/
│   │   │   │
│   │   │   ├── storage/
│   │   │   ├── security/
│   │   │   ├── config/
│   │   │   ├── exception/
│   │   │   └── common/
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       │   ├── account/
│   │       │   ├── board/
│   │       │   ├── home/
│   │       │   ├── pin/
│   │       │   └── images/
│   │       │
│   │       ├── templates/
│   │       │   ├── account/
│   │       │   ├── board/
│   │       │   ├── home/
│   │       │   ├── pin/
│   │       │   ├── fragments/
│   │       │   └── error/
│   │       │
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
├── README.md
└── .gitignore



Without subpackages for each functionality:

The Problem occurs as the application grows:
Suppose you want to modify pin functionality.
You have to navigate through multiple packages to find all the related classes.
Pin-related code becomes scattered.


Technologies :

Component	            Decision
Backend	                Java 21 + Spring Boot
Frontend	            HTML, CSS, Vanilla JavaScript
Template Engine	        Thymeleaf
Database	            New PostgreSQL database
ORM	Spring              Data JPA + Hibernate
Security	            Spring Security
Image Storage	        Cloudinary
Background Processing	Spring Async + Redis (when required)
Build Tool	            Maven
Version Control	        Git + GitHub





Django → Spring Boot mapping

Django component	Spring Boot equivalent
account_app	        account package
board_app	        board package
pin_app	            pin package
home_app	        home package
models.py	        entity
views.py	        controller + service
forms.py	        dto + validation
urls.py	            Controller request mappings
tasks.py	        Async services
settings.py	        application.properties + configuration
templates/	        Thymeleaf templates
static/	            Spring Boot static resources