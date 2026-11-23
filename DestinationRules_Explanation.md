<img width="1048" height="715" alt="image" src="https://github.com/user-attachments/assets/af775206-e680-434e-8946-583b926149f0" />DestinationRule – The most important topic today

* DestinationRule tells Envoy how to communicate with the destination service.

Think of it this way:

    - VirtualService = Which version should receive the request?
    - DestinationRule = How should Envoy communicate with that version?


3.1 DestinationRule structure

    apiVersion: networking.istio.io/v1
    kind: DestinationRule
    metadata:
      name: payment-dr
      namespace: production
    
    spec:
      host: payment.production.svc.cluster.local
    
      trafficPolicy:
        loadBalancer:
          simple: LEAST_REQUEST
    
        connectionPool:
          tcp:
            maxConnections: 100
          http:
            http2MaxRequests: 1000
    
        outlierDetection:
          consecutive5xxErrors: 5
          interval: 30s
          baseEjectionTime: 60s
    
      subsets:
        - name: v1
          labels:
            version: v1
    
        - name: v2
          labels:
            version: v2

<img width="1073" height="466" alt="image" src="https://github.com/user-attachments/assets/04c4e035-c776-4aa6-9fac-251a03b3bf31" />

<img width="1007" height="348" alt="image" src="https://github.com/user-attachments/assets/22c96cb3-cc0c-40c6-955d-58d7b2aed881" />

<img width="982" height="451" alt="image" src="https://github.com/user-attachments/assets/2ac3ac23-8407-4ef3-8a9c-8a351f660d13" />

<img width="1048" height="715" alt="image" src="https://github.com/user-attachments/assets/023c4c37-0a77-436c-8f37-a3190799b8be" />

Real-world use case: Prevent one microservice from overwhelming another microservice.

Note: These are proxy-side circuit-breaker limits, not guaranteed application capacity limits. HTTP/2 multiplexing also means request limits and connection limits are different.

<img width="987" height="731" alt="image" src="https://github.com/user-attachments/assets/540d583a-510d-4ddb-87ee-5483a952a6d4" />
<img width="1042" height="673" alt="image" src="https://github.com/user-attachments/assets/98d97edc-67fb-4ed0-a219-6c0f94706acd" />
<img width="1205" height="806" alt="image" src="https://github.com/user-attachments/assets/5748fbf0-3469-4219-bc12-ddef9e4599c1" />

<img width="962" height="577" alt="image" src="https://github.com/user-attachments/assets/e4a589bd-7680-4e2c-876b-53cb57d9ee98" />
