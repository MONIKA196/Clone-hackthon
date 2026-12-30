# Software Architecture

## High-level structure
The application is separated into a React client, FastAPI service, and MySQL database.

### Frontend component hierarchy
- `App`
  - `AuthLayout`
  - `WorkspaceLayout`
    - `Sidebar`
    - `BoardPage`
      - `BoardHeader`
      - `BoardToolbar`
      - `BoardCanvas`
        - `ListColumn`
          - `TaskCard`
      - `CreateListDialog`
      - `TaskDetailsDialog`

Reusable components should own presentation and user interaction, while API and state logic should be separated into service and state modules.

## Backend modules
- Authentication: registration, login, session/token validation.
- Boards: create, read, update, delete.
- Lists: create, read, update, delete, reorder.
- Cards: create, read, update, delete, move.
- Search: filter cards by text, label, or status.

## Example REST API plan
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register account |
| POST | `/api/auth/login` | Sign in |
| GET | `/api/boards` | List boards |
| POST | `/api/boards` | Create board |
| PATCH | `/api/boards/{id}` | Update board |
| DELETE | `/api/boards/{id}` | Delete board |
| POST | `/api/boards/{id}/lists` | Create list |
| PATCH | `/api/lists/{id}` | Update list |
| POST | `/api/lists/{id}/cards` | Create card |
| PATCH | `/api/cards/{id}` | Update or move card |
| DELETE | `/api/cards/{id}` | Delete card |

## Data model
- User: id, name, email, password_hash, created_at
- Board: id, owner_id, title, created_at, updated_at
- List: id, board_id, title, position
- Card: id, list_id, title, description, due_date, position, created_at, updated_at
- Label: id, board_id, name, color
- CardLabel: card_id, label_id

Use foreign keys and ownership checks to ensure users can access only their own workspace data.

## State and persistence
- UI state: open dialogs, active filters, selected card, drag state.
- Server state: boards, lists, cards, labels.
- Persist changes through API calls and MySQL.
- On refresh, fetch the user's boards and the selected board data.
- For card movement, update source/destination list and positions in one backend transaction where possible.

## Reliability
Validate request bodies, handle missing records and unauthorized access, use consistent error responses, and avoid exposing sensitive server details.
