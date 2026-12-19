# Module 1 / Lesson 1 — EC2 + Balerica Legacy Bank

## Lab runs (Steps 0–4, seven fresh instances, max 3 per local date)

ID line used before starting uvicorn:

```bash
whoami && TZ='America/New_York' date && ec2-metadata -i && uptime -s
```

(Change the zone if I am not on Eastern time that day. The date in each screenshot must match this table.)

| Run | Date (local) | Time zone | Instance ID | Boot time (UTC) | Public IPv4 DNS | Screenshot | Terminated? |
|-----|--------------|-----------|-------------|-----------------|-----------------|------------|-------------|
| 1 | | | | | | `screenshots/lab1_run1.jpg` | |
| 2 | | | | | | `screenshots/lab1_run2.jpg` | |
| 3 | | | | | | `screenshots/lab1_run3.jpg` | |
| 4 | | | | | | `screenshots/lab1_run4.jpg` | |
| 5 | | | | | | `screenshots/lab1_run5.jpg` | |
| 6 | | | | | | `screenshots/lab1_run6.jpg` | |
| 7 | | | | | | `screenshots/lab1_run7.jpg` | |

## Maarek quizzes

| Section | Screenshot | Done? |
|---------|------------|-------|
| 21 | `screenshots/Maarek_Section21_quiz.jpg` | |
| 23 | `screenshots/Maarek_Section23_quiz.jpg` | |
| 25 | `screenshots/Maarek_Section25_quiz.jpg` | |

## COBOL practice and git clone

Run used: TODO (run number + Instance ID). Every screenshot includes the ID line.

| Item | Screenshot | Done? |
|------|------------|-------|
| Return code 0 — success | `screenshots/cobol_rc0.jpg` | |
| Return code 4 — account not found | `screenshots/cobol_rc4.jpg` | |
| Return code 8 — business rejection | `screenshots/cobol_rc8.jpg` | |
| Return code 12 — environment failure | `screenshots/cobol_rc12.jpg` | |
| Ledger decoded with `cut` | `screenshots/cobol_ledger_decode.jpg` | |
| Homework repo cloned onto EC2 (clone only) | `screenshots/git_clone.jpg` | |

## Other required files

| File | Done? |
|------|-------|
| `lab1_notes.md` | |
| `ai_review_AlexArmour.txt` (+ share link or `ai_review_transcript_AlexArmour.txt`) | |
| `spotter_AlexArmour.txt` | |
| `AI_enabled_study_lab1.0.txt` | |

## Extra credit

| Item | Requirement | Screenshot | Done? |
|------|-------------|------------|-------|
| BAM_2.1 | `/ask` answered by Bedrock (not `offline-knowledge-base`) | `screenshots/BAM_2.1.jpg` | |
| BAM_2.2 | Baked launch template; cloud-init log + COBOL lookup with no manual install | `screenshots/BAM_2.2.jpg` | |
| BAM_2.3 | Golden AMI; uvicorn starts on AMI instance with no installer | `screenshots/BAM_2.3.jpg` | |
