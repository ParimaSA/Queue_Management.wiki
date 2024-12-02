## Domain Model
### Iteration 1
![iteration 1](https://github.com/user-attachments/assets/04b23f73-42e9-4211-a7ec-21804e774c68)

### Iteration2-3
![iteration2-3](https://github.com/user-attachments/assets/1a61a144-673a-45c7-9979-77b5f9088093)

### Current Domain model
<img width="876" alt="Screenshot 2567-11-16 at 22 14 26" src="https://github.com/user-attachments/assets/352e07c8-1e40-4746-aa05-0fb272791faa">



### Relationships
- Business ↔ Queue: One-to-many (One Business can have many Queues).
- Queue ↔ Entry: One-to-many (One Queue can have many Entries).
- Business ↔ Entry: Indirectly one-to-many.

### Description
- **Business**
  - **Attributes**: name, open_time, close_time, image
  - **Role**: Represents the organization using the queue management system.

- **Queue**
  - **Attributes**: name, prefix, estimated_time
  - **Role**: Represents a line of service or waiting list. Connects to entries and tracks their progress.

- **Entry**
  - **Attributes**: name, business, tracking_code, time_in, time_out, status
  - **Role**: Represents a customer's participation in a queue.