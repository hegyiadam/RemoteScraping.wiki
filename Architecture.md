# Components
![image](https://user-images.githubusercontent.com/25647851/79114773-6e6cca80-7d84-11ea-9c74-2a4778fe7efb.png)

***

# Master Server

## Concurrency - Active object
#### Reason
Client calls REST Api of Master Server. It is waiting for the answer. Response should be as fast as possible but the result will come later. Client should even get the result later or request for that but the response for the request should be retrieved quickly.
#### Class diagram
![image](https://user-images.githubusercontent.com/25647851/79112807-ba694080-7d7f-11ea-95de-a55b29599791.png)
#### Sequence diagram
![image](https://user-images.githubusercontent.com/25647851/79112824-c523d580-7d7f-11ea-934f-960e4237e430.png)

# Processing Server
#### Reason
Processor server will receive requests, but it will not return responses. That is why requests can come faster than it should handle the request. For this an event handling strategy is required.
#### Class diagram
![image](https://user-images.githubusercontent.com/25647851/79112867-dc62c300-7d7f-11ea-9602-48dc062af031.png)
#### Sequence diagram
![image](https://user-images.githubusercontent.com/25647851/79112874-e258a400-7d7f-11ea-8184-4c635fd5e7cb.png)
