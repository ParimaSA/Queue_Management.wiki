## Requirements

### Functional Requirements
1. Customers can join a queue and track its status on the website.
2. Customers can cancel their queue.
3. Customers will receive a notification via email when their turn in the queue is approaching (e.g., when there are fewer than 5 people ahead).
4. Visitors cannot receive notifications.
5. Both customers and visitors can view detailed information about their position in the queue, including the number of people ahead.
6. Verified business owners can create personalized queuing templates. They can define customer fields and manage multiple separate queues based on these defined fields, such as:
Table size (e.g., Big, Medium, Small)
Service type (e.g., Dining, Takeaway)
7. If the business has more than 10 queues in the queue history, customers and visitors can see the estimated waiting time.

### Nonfunctional Requirements
1. Technology Stack:
    - The system is developed using Python (version 3.11 or higher) as the primary programming language to maintain.
    - The system use the Django web framework (version 5.11 or higher) for building the web application, ensuring a secure, scalable, and modular architecture.
2. Portability:
    - The system should work on different operating systems without requiring changes. It must be easy to install and run on Windows, Linux, and macOS.
3. Cross-Platform Compatibility:
    - The system should compatible with major web browsers, including Google Chrome, Firefox, Microsoft Edge, and Safari, ensuring consistent performance and user experience across different devices.