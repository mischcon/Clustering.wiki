## Do I need to implement an interface or inherit from a class in order to execute my test on a cluster?
Yes. The class which contains your test(s) has to implement the `ClusteringTask` interface.
___
## Why do I need `ClusteringTask` interface?
The communication between 

`Java` <-----> `Scala` <-----> `VM` <-----> `Internet`

happens with help of this interface, which contains a `ProxyRequest` object.
___
## How do I send requests and receive responses within a test?
That's what the `ProxyRequest` is for. Make sure you have implemented the `ClusteringTask` interface. Then you can call `request` within your test.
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




