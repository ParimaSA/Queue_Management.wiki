## Coding Guidelines

**How to name files and how to organize them**
  - Use descriptive snake_case for file names (e.g., user_profile.py, queue_manager.py).
  - Tests should be in files prefixed with test_ (e.g., test_views.py, test_models.py).


**Code Formatting Rules**

|    Rule     |        Description         |
|-------------|----------------------------|
| Indentation | 4 spaces indentation level |
| Line Length | Max 90 characters per line |
| Blank Line  | - Two lines before top-level functions and class definitions. <br> - One line between methods inside classes.  <br> - One line at the end of file.|


**Coding Rules**
- Naming Convention 

|       Type      |   Naming Convention |             Example             |
|-----------------|---------------------|---------------------------------|
|      Variable   | Use snake_case      | queue_number, reservation_list  |
| Function/Method | Use snake_case      | add_queue, get_reservation      |
|      Class      | Use PascalCase      | QueueManager, Reservation       |
|     Constant    | Use ALL_CAPS        | MAX_QUEUES, DEFAULT_TIMEOUT     |
|     Branch      | Use kebab-case      | iteration-1-home, iteration-2-reserve-queue|
|     Commit      | Use full sentences for clarity.        | Add user authentication feature.     |
|  API Endpoints  | No verb and use hyphens |[Read this practice](https://blog.dreamfactory.com/best-practices-for-naming-rest-api-endpoints)|

- Handling Exceptions
  - When user try to go to page that does not exist, return HttpResponse404.

- When to raise an exception
  - TO BE ADDED

- Logging

| Log Level |     Situation     |      Format      |
|-----------|-------------------|------------------|
| Info      | - User login/logout <br> - Customer successfully reserve a queue <br> - Customer successfully get the queue | {user_id} from {ip_address} login/logout <br> {user_id} reserve queue at shop {shop_id} <br> {user_id} get queue at shop {shop_id}|
| Exception |                   |                  |
| Error     | - User try to login with incorrect username/password | {user_id} from {ip_address} failed to login |


- Type Hints : Add type hints to function signatures, class attributes, and return values where necessary.

- How to check coding style? : Use code formatting tools [Pyink](https://github.com/google/pyink) by Google.

```
pip install pyink
pyink path/to/your/file.py
```

- Comments and comment style
  - Comment
    - Use comments to explain why and details that are not obvious from the code.
    - Don’t explain “what” or “how” that is evident from the code itself.
  - Docstring: Add docstring to every class and method with this format.
  - How to check docstring: Using flake8-docstrings
```
pip install flake8 flake8-docstrings
flake8 path/to/your/file.py
```

- Example docstring format
```
def average(values: Collection[float|int]) -> float:
    """Compute the arithmetic average of a collection of values.

    :param values: non-empty collection of numeric values to average
    :returns: the population average of the values
    :raises ValueError: if collection is empty or contains invalid values
    """
```


