## VPC

### How can one host within a VPC any services that need to be public?
- VPC is a private network within a public cloud environment, but you can still host public services within it by using a load balancer or launching instances in a public subnet with necessary security measures to protect them from unauthorized access.
### What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
- Publicly-accessible services are those that need to be accessed over the internet, such as websites and web services. These would reside in the part of the VPC that can be accessed from the internet.
- Privately-accessible services are those that should only be accessed by other services within the VPC or authorized users connecting through a secure connection. These could include databases and application servers, and they would reside in the part of the VPC that is not directly accessible from the internet.
### What are the trade-offs of using a VPC vs traditional infrastructure?
- Using a VPC is more flexible and cost-effective, but can be more complex to manage and may have performance issues. Traditional infrastructure offers more control and customization options, but requires more upfront investment in hardware, software, and personnel.

## Things I'd like to know more about