# Task 1 – Spring Boot Basics (MVC Application)

## Project Overview
This project is **Task 1** from the *Spring Framework Apps – Projects for Everyone* course. The purpose of this task is to create a basic Spring Boot application, implement the first controller, handle HTTP requests, and display a simple HTML view using the **MVC (Model–View–Controller)** pattern.

### The project demonstrates:
* Creating a Spring Boot project from scratch
* Writing the first controller
* Handling HTTP GET requests
* Using `@ResponseBody`
* Returning an HTML view with Thymeleaf

---

## Technologies Used
* **Java**
* **Spring Boot**
* **Spring Web**
* **Thymeleaf**
* **Maven**
* **Lombok**
* **IntelliJ IDEA**

---

## Project Structure
```text
src
 └── main
     ├── java
     │   └── com.example.task1
     │       └── controller
     │           └── HelloController.java
     └── resources
         ├── templates
         │   └── greeting.html
         └── static
             └── vistula.png


```

## Creating the Project
The project was created using **Spring Initializr** with the following configuration:

* **Project:** Maven
* **Language:** Java
* **Spring Boot:** Latest stable version
* **Dependencies:**
    * Spring Web
    * Thymeleaf
    * Lombok


---

## Running the Application
1.  Open the project in **IntelliJ IDEA**
2.  Reload **Maven** dependencies
3.  Run the main Spring Boot application class
4.  Application starts on: `http://localhost:8080`

### Screenshot – Application Running in Console
![](screenshots/ss3.png)

---

## Implementing the First Controller
A controller was created to handle HTTP requests. Key annotations used:

* `@Controller`
* `@GetMapping`
* `@ResponseBody`

**The controller handles:**
* A plain text response
* An HTML view response

### Screenshot – Controller Code
![](screenshots/ss2.png)

---

## Endpoint 1 – Plain Text Response
* **URL:** `GET http://localhost:8080/`
* **Description:** Returns a plain text message confirming that the application is running.
* **Explanation:**
    1.  Browser sends a GET request
    2.  Spring maps the request to the controller method
    3.  `@ResponseBody` returns text directly in the response body


---

## Endpoint 2 – HTML View (MVC Pattern)
* **URL:** `GET http://localhost:8080/greeting`
* **Description:** Returns an HTML page rendered using Thymeleaf.
* **How it works:**
    1.  Request is sent to `/greeting`
    2.  Controller returns the view name
    3.  Spring resolves `greeting.html`
    4.  HTML page is rendered in the browser

### Screenshot – greeting.html File
![](screenshots/ss5.png)

### Screenshot – HTML Page in Browser
![](screenshots/ss6.png)

---

## Static Resources
The application uses a static image (`vistula.png`) stored in: `src/main/resources/static`. Spring Boot automatically serves static resources from this directory.


---

## Key Concepts Learned
* Spring Boot auto-configuration
* MVC architecture
* Controller creation
* HTTP request handling
* Returning text vs views
* Thymeleaf templates
* Static resource handling

---

## Project Status
* [x] Application builds successfully
* [x] Controllers work correctly
* [x] Endpoints tested in browser
* [x] MVC pattern implemented


