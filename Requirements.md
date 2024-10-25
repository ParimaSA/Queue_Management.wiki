## Requirements

### Functional Requirements
1. Customers can join a queue and track its status on the website.
   - When customers arrive at the store, the staff will assign them a queue.
   - The staff will assign a queue and provide a tracking code to the customers.
   - Customers will enter the tracking code on the website.
2. Customers can cancel their queue.
3. Customers will receive a notification via email when their turn in the queue is approaching (e.g., when there are fewer than 5 people ahead). Visitors can't get notifications but can still check their place in queue.
4. Both customers and visitors can view detailed information about their position in the queue, including the number of people ahead.
5. Business owners can create personalized queuing templates. They can define customer fields and manage multiple separate queues based on these defined fields, such as:
   - Table size (e.g., Big, Medium, Small)
   - Service type (e.g., Dining, Takeaway)
6. If the business has more than 10 queues in the queue history, customers and visitors can see the estimated waiting time.

### Nonfunctional Requirements
1. Technology Stack:
    - The system is developed using Python (version 3.11 or higher) as the primary programming language to maintain.
    - The system use the Django web framework (version 5.11 or higher) along with Django Ninja Api for building the web application, ensuring a secure, scalable, and modular architecture.
    - The frontend is coded in TypeScript using Next.js to provide a user experience that is highly interactive, performant, and modern.

2. Portability:
    - The system should work on different operating systems without requiring changes. It must be easy to install and run on Windows, Linux, and macOS.
3. Cross-Platform Compatibility:
    - The system should compatible with major web browsers, including Google Chrome, Firefox, Microsoft Edge, and Safari, ensuring consistent performance and user experience across different devices.