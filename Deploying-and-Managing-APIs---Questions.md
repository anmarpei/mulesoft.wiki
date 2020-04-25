1.- What is the purpose of API autodiscovery?

Answer:
Allows a deployed Mule application to connect with API Manager to download policies and act as its own API proxy

2.- How many Mule applications can run on a CloudHub worker?

Answer:
At most one

3.- What does an API proxy application NOT do?

Answer:
Determine which response Mule event is allowed to pass through to the API backend service

And to complete, the thing API proxy do are these: Determine which request Mule event is allowed to pass through to the API backend service; Apply runtime policies to enforce governance; Meters the traffic flowing through the proxy.

4.- What does the Mule runtime use to enforce policies and limit access to APIs?

Answer:
The Mule runtime's embedded API Gateway

5.- API Manager has been configured to enforce an SLA policy and the RAML spec has been updated with the required client_id and client_secret header requirements. 
The new RAML spec has been published to Anypoint Exchange.
What is the next step to gain access to the API?

Answer:
Request access to the API in Anypoint Exchange