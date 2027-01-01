**# Pinterest ER Diagram

```mermaid
erDiagram
    USER ||--o{ PIN : uploads
    USER ||--o{ LIKE : gives
    USER ||--o{ COMMENT : writes

    PIN ||--o{ LIKE : receives
    PIN ||--o{ COMMENT : has
    COMMENT ||--o{ COMMENT : has_replies

    USER ||--o{ BOARD : creates
    BOARD ||--o{ BOARD_PIN : contains
    PIN ||--o{ BOARD_PIN : added_to



    USER {
        int id PK
        string username
        string email
        string password
        string profile_image
    }


    PIN {
        int id PK
        int user_id FK
        string title
        string description
        string image_url
        datetime created_at
    }

    LIKE {
        int id PK
        int user_id FK
        int pin_id FK
        datetime created_at
    }

    COMMENT {
        int id PK
        int user_id FK
        int pin_id FK
        int parent_id FK
        string content
        datetime created_at
    }


    BOARD {
        int id PK
        int user_id FK
        string name
        string description
        boolean is_private
        datetime created_at
    }

    BOARD_PIN {
        int id PK
        int board_id FK
        int pin_id FK
        datetime saved_at
    }


```


#### PIN
A PIN represents a design or post uploaded by a user.

#### SAVE
A SAVE represents a design or post saved by a user in his/her account.**