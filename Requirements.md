## Requirements

### Functional Requirements
1. Customers can join a queue and track its status on the website. However, customer cannot join multiple queues for different locations at the same time.
2. Customers will be able to see the location sorted by company name, and filter by specific attributes such as category, or operating hours.
3. Customers will receive a notification via email when their turn in queue is approaching (e.g., when there are less than 5 people ahead).
4. Customers can view detailed information about their position queue, including the number of people ahead in the queue.
5. Business owners can register and get verified to have their business listed on the website, allowing customers to join queues specific to their location.
6. Verified business owners can create personalized queuing templates. They can define customer fields such as:
    - Table size (e.g., Big, Medium, Small)
    - Service Type (e.g., Haircut, Pedicure)
and they can manage multiple separate queues based on these defined fields.


### Nonfunctional Requirements
1. Written in Python
2. Uses the Django web framework
3. Portable. Can be installed and run on Windows, Linux, or MacOS.