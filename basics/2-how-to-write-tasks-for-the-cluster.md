First of all you need to include the ```Clustering.jar``` dependency into your project.
Read the '4 how to execute tasks in the cluster' section of the wiki for information about how to create this depedency file.

## Do I need to implement an interface or inherit from a class in order to execute my task on a cluster?

Yes. The class which contains your task(s) has to implement the `ClusteringTask` interface.

-----

## Why do I need `ClusteringTask` interface?

The communication between

`Java` <-----> `Scala` <-----> `VM` <-----> `Internet` 🌐

happens with help of this interface, which contains a `ProxyRequest` object.

-----

## How do I send requests and receive responses within a task?

That's what the `ProxyRequest` is for. Make sure you have implemented the `ClusteringTask` interface. Then you can call `request` within your task.
Currently there is one implementation (request & response models) for RESTful web services available, but feel free to add your own implementation.

Following example will show you how to send a REST request to any REST API and receive response from it. Therefore you'll find two container classes: `RestApiRequest` and `RestApiResponse` in the `Clustering.jar`.

```java
public class AwesomeTests implements ClusteringTask {

    @Test
    @Clustering(id="testPostRequest", members={"requests"})
    public void testPostRequest() {
        RestApiRequest req = new RestApiRequest(RequestMethod.POST, "url_to_your_rest_api");
        req.addHeader("Content-Type", "application/json");
        JsonObject json = new JsonObject();
        json.addProperty("id", "42");
        json.addProperty("name", "John Doe");
        req.setBody(json);
        RestApiResponse res = (RestApiResponse) request.getResponse(req);
        Assert.assertEquals(res.getStatusText(), "HTTP/1.1 201 OK");
    }
}
```
-----

## What about tests? Does the cluster handle JUnit test methods?

Yes it does. The cluster detects JUnit test methods by its annotation `@Test`. Then it will be executed with an `JUnitRunner`.

-----

## What about other Java testing frameworks like _Arquillian_, _TestNG_ etc.?

Currently the cluster only supports JUnit.
