                                      Module -4 Create API gateway services
                                      
  Step -1 => create a spring boot project in the name of api-gateway-service,its a simple microservice for API gateway, 
         Make sure below dependencies are added in spring initializer and check that in pom.xml file
           1.Eureka Discovery Client
           2.Reactive Gateway
  Step -2 => make sure @EnableDiscoveryClient given for main springboot class and do the application.properties configration
  Step -3 => Now run the API gateway service, now eurekha registered with three instance of order-service and product-service,and api gateway 
  Step-4 => Now we can check our routes in port 8000 for both product and order, no need to use specific port number for that service