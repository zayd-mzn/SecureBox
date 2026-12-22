# SecureBox

**Secure collaborative file sharing platform** — role-based access control, MFA, per-file ACLs, file encryption, versioning, real-time collaboration, and full activity logging.

> Academic project — INPT INE1 (2025/2026), supervised by Pr. ElKandoussi, Pr. HANIN, Pr. Ayache.

---

## Screenshots

### Login
![Login](docs/screenshots/01_login.png)

### Dashboard
![Dashboard](docs/screenshots/02_dashboard.png)

### File Manager
![File Manager](docs/screenshots/03_files.png)

### Workspaces
![Workspaces](docs/screenshots/workspace.png)

### ACL Management
![ACL Management](docs/screenshots/acl.png)

### User Management *(admin)*
![User Management](docs/screenshots/user_management.png)

### Quota Management *(admin)*
![Quota Management](docs/screenshots/quota.png)

### Activity Logs
![Activity Logs](docs/screenshots/activity_logs.png)

### Settings
![Settings](docs/screenshots/settings.png)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.10+, Flask, Flask-SocketIO |
| Frontend | React 19, React Router 7 |
| Database | SQLite (SQLAlchemy ORM) |
| Auth | Bcrypt · JWT · TOTP/OTP (MFA) |
| Encryption | Fernet symmetric encryption |
| Real-time | Socket.IO |

---

## Features

### Authentication
- Register / login by username or email
- Bcrypt password hashing, JWT sessions
- **TOTP MFA** — setup, verify, disable via settings
- MFA challenge-response on login
- Brute-force protection: 5 failed attempts → 15-minute lockout
- Password reset via OTP email

### File Management
- Upload with SHA-256 checksum and MIME validation
- Rename, move, edit content in-place
- **Fernet encryption** — password-protected file encryption
- Folder management (create, list, delete)
- File search and filtering
- Storage quota enforcement with 75%/90% warnings
- File sharing per user
- **Recycle bin** — soft delete, restore, permanent delete
- **File versioning** — automatic on re-upload, list/download/restore versions

### Real-time Collaboration
- Pessimistic file locking (lock/unlock/force-unlock)
- Live content sync via Socket.IO
- Live cursor position broadcasting
- Active viewer tracking per file
- Auto-unlock on editor disconnect

### Access Control
- Three roles: `global_admin`, `space_admin`, `user`
- Per-file, per-user ACLs: `can_read`, `can_write`, `can_delete`, `can_share`
- Workspace management with invite codes

### Admin
- User management: create, delete, change role, toggle active/inactive
- Storage quota management per user and per role
- Full activity logs: user, action, resource, IP, status, timestamp
- Log search, pagination, statistics, export

### Security
- MIME type validated against actual file bytes (`python-magic`) — rejects mismatched uploads
- Role-enforced route guards on both frontend and backend
- JWT claims carry role; all protected endpoints verify server-side

---

## Roles

| Role | Capabilities |
|------|-------------|
| `global_admin` | Full platform access — users, all files, all logs, quotas |
| `space_admin` | Manage own workspace — share files, set permissions, view space logs |
| `user` | Access only files they have been granted permission to |

---

## Setup

### Backend

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt        # Linux
# pip install -r requirements.txt      # Windows (uses python-magic-bin)
```

Create `backend/.env`:
```
SECRET_KEY=<run: python -c "import secrets; print(secrets.token_hex(32))">
DATABASE_URL=sqlite:///securebox.db
```

```bash
python init_db.py   # seeds the database with mock data
python run.py       # starts at http://localhost:5000
```

**Test credentials** (after `init_db.py`):

| Role | Username | Password |
|------|----------|----------|
| Global Admin | `admin` | `admin123` |
| Space Admin | `sarah_smith` | `password123` |
| User | `john_doe` | `password123` |

### Frontend

```bash
cd frontend
npm install
npm start   # starts at http://localhost:3000
```

### Quick start (both services)

```bash
python app_manager.py start    # starts backend + frontend
python app_manager.py stop     # stops both
python app_manager.py status   # check running status
```

---

## Project Structure

```
securebox/
├── backend/
│   ├── app/
│   │   ├── routes/        # auth, files, acl, admin, workspace, ...
│   │   ├── models.py      # User, File, ACL, Log, Notification, ...
│   │   ├── extensions.py  # db, bcrypt, jwt, cors, socketio
│   │   └── realtime.py    # Socket.IO events
│   ├── init_db.py         # seeds DB with mock data
│   └── run.py
├── frontend/
│   └── src/
│       ├── pages/         # Dashboard, MyFiles, ACLManagement, ...
│       ├── components/    # Sidebar, TopBar, Charts, LiveViewer, ...
│       ├── contexts/      # AuthContext
│       └── services/      # authService
├── docs/screenshots/
└── app_manager.py         # process manager for both services
```

---

## Troubleshooting

**Backend won't start — `SECRET_KEY` is None**
→ Make sure `.env` is inside `backend/`, not the project root.

**CORS error in browser**
→ Flask must run on port `5000`, React on port `3000`.

**Port already in use**
```bash
lsof -i :5000 && kill -9 <PID>
```

**`python-magic` error on Windows**
→ Replace `python-magic` with `python-magic-bin` in `requirements.txt`.
