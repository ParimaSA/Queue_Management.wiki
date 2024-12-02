## Requirements

## Functional Requirements
### 1. Queue Management for Customers  
- **Join and Track Queues**  
  - Customers can join a queue and track their status on the website.  
    - Staff will assign a queue to customers upon arrival at the store and provide a queue ticket.  
    - Customers can scan the provided QR code or enter the URL to access the webpage and monitor their queue status.  
  - Customers can view detailed information about their queue position, including:  
    - Number of people ahead.  
    - Estimated waiting time.  
- **Queue Notifications**  
  - Customers will receive notifications when their turn in the queue is near (e.g., fewer than 3 people ahead).  
- **Cancel Queues**  
  - Customers can cancel their queue if needed.

### 2. Queue Management for Business Owners  
- **Personalized Templates**  
  - Business owners can create and manage queues using personalized templates.  
  - Custom fields can be defined for customer categorization, such as:  
    - Table size (e.g., Big, Medium, Small).  
    - Service type (e.g., Dining, Takeaway).  
- **Predefined Templates**  
  - Available templates include common industries such as:  
    - Restaurant  
    - Bank  
    - Hospital  
- **Queue Type Limitations**  
  - Business owners are limited to creating a maximum of 16 queue types. 
 
### 3. Business Insights and Profile Management  
- **Statistics and Charts**  
  - Business owners can view detailed statistics and charts, such as:  
    - Average Waiting Time by Time Slot.  
    - Waiting Time by Day.  
- **Profile Management**  
  - Business owners can update and manage their profile.  

## Nonfunctional Requirements
1. Technology Stack:
    - The system is developed using Python (version 3.11 or higher) as the primary programming language to maintain.
    - The system use the Django web framework (version 5.11 or higher) along with Django Ninja Api for building the web application, ensuring a secure, scalable, and modular architecture.
    - The frontend is coded in TypeScript using Next.js to provide a user experience that is highly interactive, performant, and modern.

2. Portability:
    - The system should work on different operating systems without requiring changes. It must be easy to install and run on Windows, Linux, and macOS.
3. Cross-Platform Compatibility:
    - The system should compatible with major web browsers, including Google Chrome, Firefox, Microsoft Edge, and Safari, ensuring consistent performance and user experience across different devices.