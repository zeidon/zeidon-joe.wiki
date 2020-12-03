A simple REST server can be created for any Zeidon project that can serve all LODs defined in the project.  A .war file is created that can be deployed to any web container.  There are two default REST projects.  Include either one in your WAR build and deploy.

1. zeidon-jaxrs: A Java project that uses standard JAX-RS annotations for designating end-points.
1. zeidon-scalatra-rest: A Scala project that uses Scalatra for defining end-points.

See [https://github.com/DeegC/Zeidon-Northwind](sample Zeidon app) for examples on how to use these projects in your build.