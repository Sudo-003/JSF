# JSF

## Practical 1: Dependency Injection and Inversion of Control (IoC)
**Notes:** <br>
![image alt](https://github.com/Sudo-003/JSF/blob/94f4898b3f3e5917aa355eae078bfb1606346091/Screenshot%202026-08-25%20093740.png)

**`pom.xml`** <br>
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>org.example</groupId>
    <artifactId>FIRST-PROJECT</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>6.1.8</version>
        </dependency>
    </dependencies>
</project>

```
**`src/main/java/org/example/MessageService.java`** <br>
```
package org.example;

import org.springframework.stereotype.Component;

// A simple service bean. @Component tells Spring to create and manage it.
@Component
public class MessageService {

    public String getMessage() {
        return "Hello from FIRST-PROJECT Service";
    }
}

```
**`src/main/java/org/example/MessageController.java`**
```
package org.example;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class MessageController {

    // Spring injects the MessageService bean automatically (Dependency Injection).
    @Autowired
    private MessageService messageService;

    public void displayMessage() {
        System.out.println(messageService.getMessage());
    }
}

```
**`src/main/java/org/example/AppConfig.java`**
```
package org.example;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

// Java-based configuration. Spring scans this package for @Component beans.
@Configuration
@ComponentScan("org.example")
public class AppConfig {
}

```
**`src/main/java/org/example/Main.java`**
```
package org.example;

import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {
    public static void main(String[] args) {
        // The Spring container (IoC container) creates and wires the beans for us.
        ApplicationContext context =
                new AnnotationConfigApplicationContext(AppConfig.class);

        MessageController controller = context.getBean(MessageController.class);
        controller.displayMessage();
    }
}

```
## Practical 2: Spring Beans using XML Configuration
![image alt](https://github.com/Sudo-003/JSF/blob/06d7b066569adafd937c0479fb8b64a81a60ee43/Practical-2.png)

**`pom.xml`** 
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>SpringXMLDemo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>6.2.6</version>
        </dependency>
    </dependencies>
</project>

```
**`src/main/java/com/example/EmailService.java`**
```
package com.example;

public class EmailService {

    public void sendEmail() {
        System.out.println("Email Sent Successfully");
    }
}

```

**`src/main/java/com/example/CustomerService.java`**
```
package com.example;

public class CustomerService {

    // This dependency is injected by Spring through the setter (setter injection).
    private EmailService emailService;

    public void setEmailService(EmailService emailService) {
        this.emailService = emailService;
    }

    public void registerCustomer() {
        System.out.println("Customer Registered Successfully");
        emailService.sendEmail();
    }
}

```
**`src/main/resources/beans.xml`**
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="emailService" class="com.example.EmailService"/>

    <bean id="customerService" class="com.example.CustomerService">
        <!-- Inject the emailService bean into the "emailService" property -->
        <property name="emailService" ref="emailService"/>
    </bean>
</beans>

```

**`src/main/java/com/example/Main.java`**
```
package com.example;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Main {
    public static void main(String[] args) {
        // NOTE: The old XmlBeanFactory class was REMOVED in Spring 5+.
        // The modern way to load an XML bean configuration is
        // ClassPathXmlApplicationContext (it is also a BeanFactory).
        ClassPathXmlApplicationContext context =
                new ClassPathXmlApplicationContext("beans.xml");

        CustomerService customer =
                context.getBean("customerService", CustomerService.class);

        customer.registerCustomer();
        context.close();
    }
}
```

## Practical 3: Component-Based Development
![image alt](https://github.com/Sudo-003/JSF/blob/fdbd396cc01aa4ace0726e9d8605ba820f00b364/Practical-3.png)

**`pom.xml`** 

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>org.example</groupId>
    <artifactId>ComponentBasedApp</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>6.1.8</version>
        </dependency>
    </dependencies>
</project>

```
**`src/main/java/org/example/service/StudentService.java`**

```
package org.example.service;

import org.springframework.stereotype.Service;

// @Service marks this as a business-logic component.
@Service
public class StudentService {

    public String getStudentDetails() {
        // Text block (Java 15+) for a clean multi-line string.
        return """
                Student ID   : 101
                Student Name : Rahul
                Course       : MCA
                Semester     : 3
                """;
    }
}

```
**`src/main/java/org/example/controller/StudentController.java`**
```
package org.example.controller;

import org.example.service.StudentService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;

@Controller
public class StudentController {

    @Autowired
    private StudentService studentService;

    public void displayStudent() {
        System.out.println(studentService.getStudentDetails());
    }
}

```
**`src/main/java/org/example/config/AppConfig.java`**
```
package org.example.config;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan(basePackages = "org.example")
public class AppConfig {
}

```
**`src/main/java/org/example/Main.java`**
```
package org.example;

import org.example.config.AppConfig;
import org.example.controller.StudentController;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
                new AnnotationConfigApplicationContext(AppConfig.class);

        StudentController controller = context.getBean(StudentController.class);
        controller.displayStudent();
    }
}

```
## Practical 4: Spring MVC - Controller Architecture
![image alt](https://github.com/Sudo-003/JSF/blob/1960931bd056d09710e4c160edeb97bbfdd8d6c0/Practical-4.png)

**`pom.xml`**
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>org.example</groupId>
    <artifactId>SpringMvcDemo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>6.1.8</version>
        </dependency>
        <!-- Servlet API is provided by the server (Tomcat), so scope = provided -->
        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>6.0.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>

```
**`src/main/java/org/example/model/Student.java`**

```
package org.example.model;

// Model / command object. Spring binds the form fields to these properties.
public class Student {

    private String name;
    private String course;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getCourse() {
        return course;
    }

    public void setCourse(String course) {
        this.course = course;
    }
}

```
**`src/main/java/org/example/controller/StudentController.java`**

```
package org.example.controller;

import org.example.model.Student;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;

@Controller
public class StudentController {

    // Opening "/" redirects the browser to the form page.
    @GetMapping("/")
    public String home() {
        return "redirect:/studentForm";
    }

    // Shows the empty form (studentForm.jsp).
    @GetMapping("/studentForm")
    public String showForm() {
        return "studentForm";
    }

    // Handles the form submission. Spring builds the Student object from the
    // request parameters and we pass it to the view through the Model.
    @PostMapping("/register")
    public String registerStudent(Student student, Model model) {
        model.addAttribute("student", student);
        return "result";
    }
}

```
**`src/main/java/org/example/config/WebConfig.java`**

```
package org.example.config;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.ViewResolverRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
@EnableWebMvc
@ComponentScan(basePackages = "org.example")
public class WebConfig implements WebMvcConfigurer {

    // Tells Spring where the JSP view files live and their extension.
    @Override
    public void configureViewResolvers(ViewResolverRegistry registry) {
        registry.jsp("/WEB-INF/views/", ".jsp");
    }
}

```

**`src/main/java/org/example/config/WebAppInitializer.java`**
```
package org.example.config;

import org.springframework.web.servlet.support.AbstractAnnotationConfigDispatcherServletInitializer;

// Replaces the old web.xml: bootstraps the Spring DispatcherServlet.
public class WebAppInitializer
        extends AbstractAnnotationConfigDispatcherServletInitializer {

    @Override
    protected Class<?>[] getRootConfigClasses() {
        return null;
    }

    @Override
    protected Class<?>[] getServletConfigClasses() {
        return new Class<?>[]{ WebConfig.class };
    }

    @Override
    protected String[] getServletMappings() {
        return new String[]{ "/" };
    }
}

```

**`src/main/webapp/WEB-INF/views/studentForm.jsp`**

```
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head><title>Student Form</title></head>
<body>
    <h2>Student Registration Form</h2>
    <form action="register" method="post">
        Name:   <input type="text" name="name"/><br/><br/>
        Course: <input type="text" name="course"/><br/><br/>
        <input type="submit" value="Register"/>
    </form>
</body>
</html>

```

**`src/main/webapp/WEB-INF/views/result.jsp`**
```
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head><title>Result</title></head>
<body>
    <h2>Student Registered Successfully</h2>
    Name:   ${student.name}<br/>
    Course: ${student.course}<br/>
</body>
</html>

```

## Practical 5: Reading HTML Form Data
![image alt](https://github.com/Sudo-003/JSF/blob/ea1d85992704b5d7da3d421bf044501cf933ae1c/Practical-5.png)

**`pom.xml`**

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>org.example</groupId>
    <artifactId>ReadingFormData</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>6.1.8</version>
        </dependency>
        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>6.0.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>

```
**`src/main/java/org/example/model/Student.java`**
```
package org.example.model;

public class Student {

    private String name;
    private String course;

    public Student() {
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getCourse() {
        return course;
    }

    public void setCourse(String course) {
        this.course = course;
    }
}

```

**`src/main/java/org/example/controller/HomeController.java`**
```
package org.example.controller;

import org.example.model.Student;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;

@Controller
public class HomeController {

    @GetMapping("/")
    public String home() {
        return "studentForm";
    }

    @GetMapping("/studentForm")
    public String showForm() {
        return "studentForm";
    }

    // @RequestParam reads each field of the submitted HTML form by name.
    @PostMapping("/register")
    public String register(@RequestParam("name") String name,
                           @RequestParam("course") String course,
                           Model model) {
        Student student = new Student();
        student.setName(name);
        student.setCourse(course);
        model.addAttribute("student", student);
        return "result";
    }
}

```
**`src/main/java/org/example/config/WebConfig.java`**

```
package org.example.config;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.ViewResolverRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
@EnableWebMvc
@ComponentScan(basePackages = "org.example")
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void configureViewResolvers(ViewResolverRegistry registry) {
        registry.jsp("/WEB-INF/views/", ".jsp");
    }
}

```
**`src/main/java/org/example/config/WebAppInitializer.java`**
```
package org.example.config;

import org.springframework.web.servlet.support.AbstractAnnotationConfigDispatcherServletInitializer;

// Bootstraps the DispatcherServlet without a web.xml file.
public class WebAppInitializer
        extends AbstractAnnotationConfigDispatcherServletInitializer {

    @Override
    protected Class<?>[] getRootConfigClasses() {
        return null;
    }

    @Override
    protected Class<?>[] getServletConfigClasses() {
        return new Class<?>[]{ WebConfig.class };
    }

    @Override
    protected String[] getServletMappings() {
        return new String[]{ "/" };
    }
}

```

**`src/main/webapp/WEB-INF/views/studentForm.jsp`**
```
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head><title>Student Form</title></head>
<body>
    <h2>Enter Student Details</h2>
    <form action="register" method="post">
        Name:   <input type="text" name="name"/><br/><br/>
        Course: <input type="text" name="course"/><br/><br/>
        <input type="submit" value="Submit"/>
    </form>
</body>
</html>

```
**`src/main/webapp/WEB-INF/views/result.jsp`**

```
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head><title>Result</title></head>
<body>
    <h2>Form Data Received</h2>
    Name:   ${student.name}<br/>
    Course: ${student.course}<br/>
</body>
</html>

```
## Practical 6: Form Validation and Custom Validation
![image alt](https://github.com/Sudo-003/JSF/blob/c6fb88f5e72621b92ad2d151b0e08f73c17b6f78/Practical-6.png)

**`pom.xml`**
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>SpringValidationDemo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>6.1.8</version>
        </dependency>

        <!-- Bean Validation implementation (correct groupId is
             org.hibernate.validator, NOT org.hibernate.validation) -->
        <dependency>
            <groupId>org.hibernate.validator</groupId>
            <artifactId>hibernate-validator</artifactId>
            <version>8.0.1.Final</version>
        </dependency>

        <!-- Expression Language, required by hibernate-validator at runtime -->
        <dependency>
            <groupId>org.glassfish</groupId>
            <artifactId>jakarta.el</artifactId>
            <version>4.0.2</version>
        </dependency>

        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>6.0.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>

```
**`src/main/java/com/example/model/Student.java`**
```
package com.example.model;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;

// Standard (annotation-based) validation rules are declared right on the fields.
public class Student {

    @NotBlank(message = "Name is required")
    private String name;

    @Email(message = "Please enter a valid email")
    @NotBlank(message = "Email is required")
    private String email;

    // Custom rule for this field is handled by StudentValidator.
    private String course;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getCourse() {
        return course;
    }

    public void setCourse(String course) {
        this.course = course;
    }
}

```
**`src/main/java/com/example/validator/StudentValidator.java`**
```
package com.example.validator;

import com.example.model.Student;
import org.springframework.stereotype.Component;
import org.springframework.validation.Errors;
import org.springframework.validation.Validator;

// Custom validator: rules that annotations alone cannot express.
@Component
public class StudentValidator implements Validator {

    @Override
    public boolean supports(Class<?> clazz) {
        return Student.class.equals(clazz);
    }

    @Override
    public void validate(Object target, Errors errors) {
        Student student = (Student) target;

        // Business rule: course must be "MCA".
        if (student.getCourse() == null || !student.getCourse().equals("MCA")) {
            errors.rejectValue("course", "course.invalid",
                    "Course must be MCA");
        }
    }
}

```

**`src/main/java/com/example/controller/StudentController.java`**
```
package com.example.controller;

import com.example.model.Student;
import com.example.validator.StudentValidator;
import jakarta.validation.Valid;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

@Controller
public class StudentController {

    @Autowired
    private StudentValidator studentValidator;

    // Show the empty form. An empty Student object is added so the
    // Spring form tags can bind to it.
    @GetMapping("/studentForm")
    public String showForm(Model model) {
        model.addAttribute("student", new Student());
        return "studentForm";
    }

    @PostMapping("/register")
    public String register(@Valid @ModelAttribute("student") Student student,
                           BindingResult result) {

        // Run the custom validator in addition to the annotation checks.
        studentValidator.validate(student, result);

        // If anything failed, go back to the form and show the errors.
        if (result.hasErrors()) {
            return "studentForm";
        }
        return "success";
    }
}

```
**`src/main/java/com/example/config/WebConfig.java`**
```
package com.example.config;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.ViewResolverRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
@EnableWebMvc
@ComponentScan(basePackages = "com.example")
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void configureViewResolvers(ViewResolverRegistry registry) {
        registry.jsp("/WEB-INF/views/", ".jsp");
    }
}

```
**`src/main/webapp/WEB-INF/web.xml`**
```
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
         https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">

    <servlet>
        <servlet-name>dispatcher</servlet-name>
        <servlet-class>
            org.springframework.web.servlet.DispatcherServlet
        </servlet-class>
        <init-param>
            <param-name>contextClass</param-name>
            <param-value>
                org.springframework.web.context.support.AnnotationConfigWebApplicationContext
            </param-value>
        </init-param>
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>com.example.config.WebConfig</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>dispatcher</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
</web-app>

```
**`src/main/webapp/WEB-INF/views/studentForm.jsp`**
```
<%@ page contentType="text/html;charset=UTF-8" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
<html>
<head><title>Student Registration</title></head>
<body>
    <h2>Student Registration Form</h2>

    <form:form action="register" method="post" modelAttribute="student">
        <table>
            <tr>
                <td>Name:</td>
                <td><form:input path="name"/></td>
                <td><form:errors path="name" cssStyle="color:red"/></td>
            </tr>
            <tr>
                <td>Email:</td>
                <td><form:input path="email"/></td>
                <td><form:errors path="email" cssStyle="color:red"/></td>
            </tr>
            <tr>
                <td>Course:</td>
                <td><form:input path="course"/></td>
                <td><form:errors path="course" cssStyle="color:red"/></td>
            </tr>
            <tr>
                <td colspan="3"><input type="submit" value="Register"/></td>
            </tr>
        </table>
    </form:form>
</body>
</html>

```

**`src/main/webapp/WEB-INF/views/success.jsp`**
```
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head><title>Success</title></head>
<body>
    <h2>Registration Successful</h2>
</body>
</html>

```
## Practical 7: Aspect-Oriented Programming (AOP)
![image alt](https://github.com/Sudo-003/JSF/blob/1c68c419ff196f337f7d98a3175b422346a1c547/Practical-7.png)

**`pom.xml`**
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>SpringAOPDemo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- Spring Context -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>6.1.8</version>
        </dependency>
        <!-- Spring AOP -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-aop</artifactId>
            <version>6.1.8</version>
        </dependency>
        <!-- AspectJ weaver: needed for @Aspect / @Before / @After annotations -->
        <dependency>
            <groupId>org.aspectj</groupId>
            <artifactId>aspectjweaver</artifactId>
            <version>1.9.22</version>
        </dependency>
    </dependencies>
</project>

```
**`src/main/java/com/example/service/StudentService.java`**
```
package com.example.service;

import org.springframework.stereotype.Component;

@Component
public class StudentService {

    public void displayMessage() {
        System.out.println("Welcome to Spring AOP Practical");
    }

    public void calculate() {
        int sum = 10 + 20;
        System.out.println("Addition = " + sum);
    }
}

```
**`src/main/java/com/example/aspect/LoggingAspect.java`**
```
package com.example.aspect;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

// An aspect is a class that holds cross-cutting logic (here: logging).
@Aspect
@Component
public class LoggingAspect {

    // Runs BEFORE every method inside StudentService.
    @Before("execution(* com.example.service.StudentService.*(..))")
    public void beforeMethod(JoinPoint jp) {
        System.out.println("LOG : Method Started");
        System.out.println("Method Name : " + jp.getSignature().getName());
    }

    // Runs AFTER every method inside StudentService.
    @After("execution(* com.example.service.StudentService.*(..))")
    public void afterMethod(JoinPoint jp) {
        System.out.println("LOG : Method Completed");
        System.out.println("Method Name : " + jp.getSignature().getName());
    }
}

```
**`src/main/java/com/example/config/AppConfig.java`**
```
package com.example.config;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.EnableAspectJAutoProxy;

@Configuration
@ComponentScan(basePackages = "com.example")
@EnableAspectJAutoProxy   // turns on Spring AOP proxying
public class AppConfig {
}

```
**`src/main/java/com/example/MainApp.java`**
```
package com.example;

import com.example.config.AppConfig;
import com.example.service.StudentService;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class MainApp {
    public static void main(String[] args) {
        ApplicationContext context =
                new AnnotationConfigApplicationContext(AppConfig.class);

        StudentService service = context.getBean(StudentService.class);

        service.displayMessage();
        System.out.println();
        service.calculate();
    }
}

```
