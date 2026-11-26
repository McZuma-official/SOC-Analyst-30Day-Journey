#Days 05-06: Linux Log Parsing & CLI Telementry Notes

Core Concepts
-Log Location: System logs are stored as plaon text inside '/var/log/'
-Log Parsing: Using command-line tools to slice, filter and count log lines instead of reading them manually.

Essential log Parsing Commands
-grep: Filters text to find lines containing a specific keyword or pattern
-awk: Splits lines by spaces or delimiters to isolate specific columns or fields
-sort: Arranges data alphabetically or numerically to group identical items together
-uniq -c: Collapses duplicate consecutive lines and prepends a count of how many times each appeared.

Common SOC Analysis WOrkflow
Chaining commands together using the pipe symbol ('|') to identify brute-force attacks: '''bash
grep "failed password" /var/log/auth.log | awk "{print $11}' | sort | uniq -c | sort -nr