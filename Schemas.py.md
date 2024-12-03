
## Overview
This Python script defines the data models (schemas) for chat responses. The schemas are built using Pydantic, a data validation library that enforces structure and validates input data types. The `ChatResponse` schema defines the expected structure of a response message in the sindabad chat app, including validation rules for certain fields.

## Modules
- `pydantic`: A library used to define data models and validate them. It ensures that the incoming data adheres to the defined schema and automatically raises errors if validation fails.

## Classes

### `ChatResponse`
The `ChatResponse` class represents a chat message response. It inherits from `BaseModel` and defines three fields:
- `sender`: Specifies the sender of the message, either `"bot"` or `"you"`.
- `message`: Contains the content of the chat message.
- `type`: Represents the type of message, which can be `"start"`, `"stream"`, `"end"`, `"error"`, or `"info"`.

#### Fields:
- `sender` (str): The sender of the message. This field must be either `"bot"` or `"you"`.
- `message` (str): The content of the message being sent.
- `type` (str): The type of the message. Possible values are `"start"`, `"stream"`, `"end"`, `"error"`, or `"info"`.

#### Validators:
- **`sender_must_be_bot_or_you(cls, v)`**:
  - **Purpose**: Ensures the value of the `sender` field is either `"bot"` or `"you"`. 
  - **Validation Rule**: Raises a `ValueError` if the `sender` is neither `"bot"` nor `"you"`.
  
- **`validate_message_type(cls, v)`**:
  - **Purpose**: Ensures the value of the `type` field is one of the predefined valid types: `"start"`, `"stream"`, `"end"`, `"error"`, or `"info"`.
  - **Validation Rule**: Raises a `ValueError` if the `type` is not one of the allowed values.

### Example of Usage

```python
from pydantic import ValidationError

# Valid response
try:
    valid_response = ChatResponse(sender="bot", message="Hello!", type="start")
    print(valid_response)
except ValidationError as e:
    print("Validation error:", e)

# Invalid sender
try:
    invalid_response = ChatResponse(sender="unknown", message="Hello!", type="start")
except ValidationError as e:
    print("Validation error:", e)  # Will raise error due to invalid sender
