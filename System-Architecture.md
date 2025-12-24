## System Architecture

### Architecture Overview
- Frontend communicates with backend using HTTP requests
- PHP processes business logic and transactions
- MySQL stores data with indexing and concurrency control

### Components
- User Interface (HTML, CSS)
- Application Layer (PHP)
- Database Layer (MySQL InnoDB)
<img width="1008" height="565" alt="_- visual selection (2)" src="https://github.com/user-attachments/assets/3713138c-e610-440e-b0b4-5cffc94b393e" />
<img width="792" height="702" alt="_- visual selection (3)" src="https://github.com/user-attachments/assets/084e6aa4-4fa6-4362-98d0-1060685c5f92" />
<img width="616" height="500" alt="_- visual selection" src="https://github.com/user-attachments/assets/f4275acb-4ad1-4f5c-b689-9dd8374d191c" />
<img width="3128" height="1837" alt="NotebookLM Mind Map (1)" src="https://github.com/user-attachments/assets/73692248-9915-4257-ab3a-1830c1181f2a" />

graph TD
A[Student] --> B[Frontend<br/>(HTML, CSS)]
B --> C[Backend<br/>(PHP)]
C --> D[MySQL Database]
D --> C
C --> E[Result & Statistics]
