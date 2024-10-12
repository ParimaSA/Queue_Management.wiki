## Requirements

### Functional Requirements
1. Customers can join a queue and track its status on the website. However, customer cannot join multiple queues for different locations at the same time.
2. Customers can cancel their current queue and switch to a new one before their turn is reached.
3. Customers will be able to see the location sorted by company name, and filter by specific attributes such as category, or operating hours.
4. Customers will receive a notification via email when their turn in queue is approaching (e.g., when there are less than 5 people ahead).
5. Customers can view detailed information about their position queue, including the number of people ahead in the queue.
6. Business owners can register and get verified to have their business listed on the website, allowing customers to join queues specific to their location.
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