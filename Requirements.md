## Requirements

### Functional Requirements
1. Customers can join a queue and track its status on the website.
2. Customers can cancel their queue.
3. Customers will receive a notification via email when their turn in queue is approaching (e.g., when there are less than 5 people ahead).
4. Visiter cannot receive notification.
5. Both customer and visiter can view detailed information about their position queue, including the number of people ahead in the queue.
7. Verified business owners can create personalized queuing templates. They can define customer fields and they can manage multiple separate queues based on these defined fields such as:
    - Table size (e.g., Big, Medium, Small)
    - Service Type (e.g., Haircut, Pedicure)
8. Verified business owners can set time slots for their services, specifying the maximum number of customers they can accommodate within each slot. For example, in a 2-hour time slot, they may set a capacity limit of 10 customers.
    - Capacity Limitation: If the maximum capacity for a time slot is reached, no additional customers can join the queue for that time slot.
    - Manual Editing: A feature will be available for the queue manager to manually edit time slots and their capacities to accommodate unexpected scenarios, ensuring flexibility in managing customer flow.

### Nonfunctional Requirements
1. Technology Stack:
    - The system is developed using Python (version 3.11 or higher) as the primary programming language to maintain.
    - The system use the Django web framework (version 5.11 or higher) for building the web application, ensuring a secure, scalable, and modular architecture.
2. Portability:
    - The system should work on different operating systems without requiring changes. It must be easy to install and run on Windows, Linux, and macOS.
3. Cross-Platform Compatibility:
    - The system should compatible with major web browsers, including Google Chrome, Firefox, Microsoft Edge, and Safari, ensuring consistent performance and user experience across different devices.