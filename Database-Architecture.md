# Models

* Item
* Column
* Board
* User

# Associations
| Model      | Attributes                                | Relationships                              |  
|:-----------|-------------------------------------------|--------------------------------------------|
| **Item**   | title, body, position link, color         | **belongs_to**: Column                     |
| **Column** | title, , contents: _{ Item[]: position }_ | **has_many**: Items, **belongs_to**: Board |
| **Board**  | title, contents: _{ Column[]: position }_ | **has_many**: Columns, **belongs_to**: User|
| **User**   | email, password, projects: _Board[]_      | **has_many**: Boards                       |

