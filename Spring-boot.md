Currently, the only Spring helpers is to be able to map a Controller to only listen on a certain subdomain.

In order to mark a Spring Controller to only listen on certain subdomains, you can use the following annotation on your class:
```java
@SubdomainController("yoursubdomain")
...
```