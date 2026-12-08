# Production Incident - Pipeline failure:

Deployment got started, but it got failed in between:  what will you do?

will you start looking at your yaml, or will you start checking if the issue is with developers code?

what is the first step you take?
- first step is find out which stage of the pipeline it failed,
- then go through the logs, and find out what actually the problem is?
- found out in the logs that the service connection got expired, due to the secret got expired
  the error from the log is:
  <img width="1329" height="73" alt="image" src="https://github.com/user-attachments/assets/f451c34c-6732-4e53-bc3b-fd3b6cc79d4c" />

<img width="1332" height="175" alt="image" src="https://github.com/user-attachments/assets/a581d088-4391-4fc2-a3c4-73fc744bed55" />
it says azure login failed, what does that mean, it means that our pipeline uses azure connection to authenticate with Azure, if the secret expires, the azure authentication will automatically fails.

since, we now know what the issue is, we updated the new credentials, and re-run the pipeline - this time the pipeline ran successfully without any issue.
