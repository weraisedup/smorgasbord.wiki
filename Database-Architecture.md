# Models

* Item
* Column
* Board
* User

# Associations
| Model      | Attributes                                                         | Relationships                              |  
|:-----------|--------------------------------------------------------------------|--------------------------------------------|
| **Item**   | title, body, link (external), color                                | **belongs_to**: Column                     |
| **Column** | title, contents: _[{ item_id, position }, ...]_                    | **has_many**: Items, **belongs_to**: Board |
| **Board**  | title, link (self), contents: _[{ column_id, position }, ...]_     | **has_many**: Columns, **has_many**: Users |
| **User**   | email, password, projects: [{board_id, is_owner? }, ...]           | **has_many**: Boards                       |

