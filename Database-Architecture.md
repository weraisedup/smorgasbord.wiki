# Models

* Item
* Column
* Board
* User

# Associations
| Model      | Attributes                                                         | Relationships                              |  
|:-----------|--------------------------------------------------------------------|--------------------------------------------|
| **Item**   | title, body, link (external), color                                | **belongs_to**: Column                     |
| **Column** | title, contents: [`{ item_id, position }`, ...]                    | **has_many**: Items, **belongs_to**: Board |
| **Board**  | title, link (self), contents: [`{ column_id, position }`, ...]     | **has_many**: Columns, **has_many**: Users |
| **User**   | email, password, projects: [`{ board_id, is_owner? }`, ...]           | **has_many**: Boards                       |

