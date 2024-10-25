## Domain Model
### Iteration 1
![iteration 1](https://github.com/user-attachments/assets/04b23f73-42e9-4211-a7ec-21804e774c68)

### Other Iterations
![iteration2-3](https://github.com/user-attachments/assets/1a61a144-673a-45c7-9979-77b5f9088093)

### Relationships
- An Entry (queue record) belongs to a Queue (eg. Small, Medium, Big, etc.) that belongs to the Business Object.
- CustomerQueue will store the Customer along with their Entry object to keep track of the queues the customer is in. (the customer can join many queues).