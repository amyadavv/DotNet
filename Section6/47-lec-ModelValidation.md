# Model Validation 

1. We have built our API and it's usable now for the clients of this API.

2. For example, any website built with Angular react or simple HTML and JavaScript is able to consume this API and they are talking to the different operations or endpoints that this API exposes because we are letting clients get, update, delete or add the data.

3. Now we have to really validate the models that they are sending in and this is what model validation is all about.

4. We need to have model validations on the endpoints that we expose and receive data. For example, we have the update work API and we have the delete work API as well or the ADD work API. So we need to check if the data in these properties are valid and if it is valid only then proceed ahead. Otherwise we respond back with an http 400 response back, which is a bad request.

5. By sending a bad request to the client, we are asking the client to correct the data before they can submit again.