Chat App Implementation Plan

##### 1. Database & Model

- Create Chat and Messages tables
- Define one-to-many relationship
- Add indexes (updated_at, chat_id)

##### 2. Backend (FastAPI)

- Implement Core APIs:
	- GET /chats -> fetch chat summaries (sorted by recency)
	- GET /chats/{id} -> fetch full chat (ordered messages)
	- POST /chats -> create new chat (generate title + store first message)
	- POST /chats/{id}/messages -> append message + update updated_at
- Add:
	- Title generation logic
	- error handling

##### 3. Frontend (React)

- Build UI components
	- ChatSidebar -> list chats, highlight active, handling empty/error
	- ChatWindow -> display messages
- Message State:
	- Chat list
	- Selected chat
	- loading + error states
- Implement Flows:
	- load sidebar
	- open chat
	- create chat
	- append message

##### 4. Integration

	- Connect frontend with backend APIs
	- Ensure correct ordering
		- chats -> recent first
		- messages -> chronological
	- Update sidebar dynamically
