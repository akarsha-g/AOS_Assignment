# Repository Structure

AOS_Assignment1/
├── Process_manager/
│   └── process_manager.sh        # Bash – Data Centre Process Manager
├── Job_scheduler/
│   ├── scheduler.py              # Python – HPC Job Scheduler
│   ├── job_queue.txt             # Pending jobs storage
│   └── completed_jobs.txt        # Completed jobs record
├── Submission_system/
│   ├── submission.sh             # Bash – Submission System Menu
│   ├── validator.py              # Python – Hash-based Duplicate Detector
│   └── hash_database.txt         # SHA-256 hash registry
├── logs/
│   ├── system_monitor_log.txt    # Task 1 audit log
│   ├── scheduler_log.txt         # Task 2 audit log
│   └── submission_log.txt        # Task 3 audit log
├── ArchiveLogs/                  # Compressed log archive destination
└── README.md

# Execution Instructions
# Prerequisites

- Linux / macOS (POSIX-compliant shell)
- Bash 4.0+
- Python 3.6+
- Standard utilities: `gzip`, `find`, `du`, `df`, `free`, `ps`, `top`, `vmstat`, `stat`, `bc`

Make all scripts executable before first run:

chmod +x task1_process_manager/process_manager.sh
chmod +x task3_submission_system/submission.sh
chmod +x task2_job_scheduler/scheduler.py
chmod +x task3_submission_system/validator.py

# Task 1 – Process Manager

cd task1_process_manager
bash process_manager.sh

**Menu Options:**
1. Monitor System Resources (CPU / Memory via `top`, `free`, `vmstat`)
2. Process Management – view top 10 memory consumers; safely terminate by PID
3. Disk Usage Inspection – enter a directory path; view `df` and `du` output
4. Log File Detection & Archiving – scan for `.log` files > 50 MB; compress to `ArchiveLogs/`
5. Exit (requires Y/N confirmation)

All actions are logged to `logs/system_monitor_log.txt`.

# Task 2 – HPC Job Scheduler

cd task2_job_scheduler
python3 scheduler.py

**Menu Options:**
1. View Pending Jobs – display all jobs in `job_queue.txt`
2. Submit Job – enter StudentID, JobName, ExecutionTime, Priority (1–10)
3. Run Scheduler – choose Round Robin (5s quantum) or Priority (highest first)
4. View Completed Jobs – display `completed_jobs.txt`
5. Exit (requires Y/N confirmation)

**Job Queue Format (`job_queue.txt`):**

StudentID | JobName | ExecutionTime | Priority
IT2024 | DataAnalysis | 20 | 8


All scheduling events are logged to `logs/scheduler_log.txt`.

# Task 3 – Secure Submission System

cd task3_submission_system
bash submission.sh

**Menu Options:**
1. Submit Assignment – validates format (.pdf/.docx), size (≤5 MB), and checks for duplicate content
2. Check if File Already Submitted – hash-checks a file against `hash_database.txt`
3. List Submitted Files – shows all files in the `submissions/` directory
4. Simulate Login – tests account locking (3 failed attempts) and suspicious activity detection (60s window)
5. Exit (requires Y/N confirmation)

**Login Simulation Note:** For the demo, the correct password equals the Student ID (e.g., password `IT2024` for student `IT2024`).

All events (logins, submissions, validations) are logged to `logs/submission_log.txt`.

# Scheduling Algorithms

| Algorithm     | Behaviour                                              |
|---------------|--------------------------------------------------------|
| Round Robin   | Each job gets a 5-second quantum; remainder re-queued  |
| Priority      | Jobs sorted by priority (10 = highest) and run in full |

# Security Features (Task 3)

| Control                     | Detail                                       |
|-----------------------------|----------------------------------------------|
| File format validation      | Only .pdf and .docx accepted                 |
| File size limit             | Maximum 5 MB per submission                  |
| Duplicate detection         | SHA-256 hash compared against database       |
| Account locking             | Locked after 3 consecutive failed logins     |
| Suspicious activity         | Multiple attempts within 60 seconds flagged  |
| Audit logging               | All events timestamped in submission_log.txt |