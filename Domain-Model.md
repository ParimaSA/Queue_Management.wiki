## Domain Model
### Iteration 1
![iteration 1](https://github.com/user-attachments/assets/04b23f73-42e9-4211-a7ec-21804e774c68)

### Iteration2-3
![iteration2-3](https://github.com/user-attachments/assets/1a61a144-673a-45c7-9979-77b5f9088093)

### Current Domain model
<img width="876" alt="Screenshot 2567-11-16 at 22 14 26" src="https://github.com/user-attachments/assets/352e07c8-1e40-4746-aa05-0fb272791faa">



### Relationships
- An Entry (queue record) belongs to a Queue (eg. Small, Medium, Big, etc.) that belongs to the Business Object.
- CustomerQueue will store the Customer along with their Entry object to keep track of the queues the customer is in. (the customer can join many queues).