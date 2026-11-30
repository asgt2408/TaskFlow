# TaskFlow

TaskFlow is a daily data structures and algorithms (DSA) practice tracker for a classroom. An admin assigns a question to a date. Students see the same assignments and record their own completion and difficulty. Admins can choose a student to view that student's task status and analytics.

- **Frontend:** Streamlit
- **API:** FastAPI and Swagger UI
- **Storage:** MySQL with SQLAlchemy

## Run locally

Use Python 3.12 or newer and a running MySQL service. From the project root, create a virtual environment and install the dependencies.

~~~sh
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
~~~

Select your existing TaskFlow database, or create an empty one for a fresh setup.

~~~sql
CREATE DATABASE IF NOT EXISTS taskflow CHARACTER SET utf8mb4;
~~~

Set the following values in your local `.env`. Use your database credentials and database name. Percent-encode reserved characters in the database password if needed. Generate the JWT secret with `python -c 'import secrets; print(secrets.token_urlsafe(48))'`. Keep your local credentials out of commits.

~~~dotenv
DATABASE_URL=mysql+pymysql://db_user:db_password@127.0.0.1:3306/taskflow?charset=utf8mb4
TASKFLOW_JWT_SECRET=replace_with_your_generated_secret
TASKFLOW_API_ORIGIN=http://localhost:8000
TASKFLOW_APP_URL=http://localhost:8001
TASKFLOW_API_URL=http://localhost:8000
TASKFLOW_TIMEZONE=Asia/Kolkata
~~~

For an existing `tasks` table, FastAPI expects a unique constraint on `(ques_no, task_date)`. If the constraint is missing, check for existing duplicates first.

~~~sql
SELECT ques_no, task_date, COUNT(*) AS copies
FROM tasks
GROUP BY ques_no, task_date
HAVING COUNT(*) > 1;
~~~

Review any duplicates that appear. If the query returns zero rows and the constraint is missing, add it once.

~~~sql
ALTER TABLE tasks
ADD CONSTRAINT uq_tasks_question_date UNIQUE (ques_no, task_date);
~~~

Start the API and the UI in separate terminals from the project root with the virtual environment active.

~~~sh
python -m uvicorn main:app --reload --port 8000
~~~

~~~sh
python -m streamlit run app.py --server.port 8001
~~~

Open [TaskFlow](http://localhost:8001) or [Swagger UI](http://localhost:8000/docs). Use `localhost` in the browser for both services so the login origin and session cookie use the same hostname.

## Run with Docker Compose

The Compose file expects a local image called `taskflow:v2`. Build it using the backend Dockerfile. Before building, ensure your local `.dockerignore` excludes `.env`, `.git` and virtual environment directories so credentials and local files stay outside the image.

~~~sh
docker build -f Dockerfile.backend -t taskflow:v2 .
~~~

In the backend's local `DATABASE_URL`, use `host.docker.internal` on Docker Desktop if MySQL runs on your Mac. Use `127.0.0.1` for a FastAPI process running directly on the Mac.

For Docker, create a local `docker_compose.local.yaml` with the settings below. The backend serves FastAPI and the frontend uses the internal `backend` service address for its API calls.

~~~yaml
services:
  backend:
    command: ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
    env_file:
      - .env
    environment:
      TASKFLOW_API_ORIGIN: "http://localhost:8000"
      TASKFLOW_APP_URL: "http://localhost:8001"

  frontend:
    environment:
      TASKFLOW_API_URL: "http://backend:8000"
      TASKFLOW_API_ORIGIN: "http://localhost:8000"
~~~

~~~sh
docker compose -f docker_compose.yaml -f docker_compose.local.yaml up -d
docker compose -f docker_compose.yaml -f docker_compose.local.yaml ps
curl -fsS -o /dev/null http://localhost:8000/docs
curl -fsS http://localhost:8001/_stcore/health
~~~

If a port is already allocated, check `docker ps` for older containers using it. If FastAPI exits, inspect `docker compose -f docker_compose.yaml -f docker_compose.local.yaml logs --tail=60 backend`.

## Demo

Create two student accounts with **Create student account**. Public signup assigns the `User` role. Use an existing admin account or promote a designated demo account in MySQL using its email.

~~~sql
UPDATE users
SET role = 'Admin'
WHERE email = 'admin@example.com' AND role = 'User';
~~~

1. Sign in as the admin and assign a question for today.
2. Sign in as the first student and mark the question complete with a difficulty.
3. Sign in as the second student and verify their copy still appears Pending.
4. Sign in as the admin and switch between students in **Task status** or **Analytics** to compare their progress.

The `tasks` table holds shared assignments. The `task_progress` table stores completed work by student and assignment.

## Scrum board

Use sprint labels to group stories and the lists to track their current state.

**Product Backlog → Sprint To Do → In Progress → Review / Test → Done**

| Sprint | Goal | Stories |
| --- | --- | --- |
| 1 | An admin can assign a dated question and a student can view it. | US-01 Sign-in, US-02 Assign a question, US-03 View tasks, US-04 Prevent duplicates |
| 2 | A student can keep working after a refresh and record their own progress. | US-05 Individual completion, US-06 Session persistence |
| 3 | Students and admins can review progress by student. | US-07 Personal analytics, US-08 Admin student selector |

Keep US-09 (Student signup) in the Product Backlog until it is selected. Add acceptance checks to each story card and move it to **Done** after those checks pass.

[Agile development report](https://github.com/asgt2408/TaskFlow/blob/4d833d041318fa42d5e0c3c7719d5605b9ef32f2/docs/TaskFlow_Agile_Development_Report_Black_Calibri.pdf)
