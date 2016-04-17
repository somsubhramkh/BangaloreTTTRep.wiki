
1. Create resources folder under webapp folder.
2. Put all the JS, css files inside the resources folder.
3. create a folder called images inside the resources folder.
4. put all the images required for your project inside the images folder.
5. add the following lines to the dispatcher-servlet.xml:

`<beans xmlns="http://www.springframework.org/schema/beans"`
	`xmlns:context="http://www.springframework.org/schema/context"`
	`xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
	`xmlns:mvc="http://www.springframework.org/schema/mvc"`
	`xsi:schemaLocation="`
`http://www.springframework.org/schema/beans`
`http://www.springframework.org/schema/beans/spring-beans-3.0.xsd`
`http://www.springframework.org/schema/context`
`http://www.springframework.org/schema/context/spring-context-3.0.xsd`
`http://www.springframework.org/schema/mvc`
`http://www.springframework.org/schema/mvc/spring-mvc-4.1.xsd">`


`<mvc:annotation-driven/>`
	`<mvc:default-servlet-handler/>`
	
	
 	  `<mvc:resources mapping="/resources/**" location="/resources/"></mvc:resources>`

6. Add the following code inside the jsp files:

  `<%@taglib prefix="spring" uri="http://www.springframework.org/tags" %>`


`<head>`

`<script src="https://code.jquery.com/jquery.js"></script>`

`<spring:url value="/resources/bootstrap.min.css" var="bootstrapmincss"></spring:url>`
`<spring:url value="/resources/bootstrap.min.js" var="bootstrapminjs"></spring:url>`
`<spring:url value="/resources/images" var="images"></spring:url>`
`<script src="https://code.jquery.com/jquery.js"></script>`
`<link href="${bootstrapmincss}" rel="stylesheet"/>`
`<script src="${bootstrapminjs}"></script>`


`<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.6.1/css/font-awesome.min.css">`
`<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">`


`</head>`

7. get the images using the following:

`<img src="${images}/Logo.JPG" width="70px">`
