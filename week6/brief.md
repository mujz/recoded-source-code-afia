# Week 6: review an agent's pull request

> **Rojin (developer), on Slack, 23 December:** The agent built WhatsApp self-service for the Duhok launch: patients can see and cancel their appointments by message. The Duhok manager wants it live next week. All the tests pass. Can you review it before I merge? The change is in `week6/agent-change.patch` and the agent's PR description is in `week6/pr-description.md`.

The whole change was written by a coding agent. Some of it is good. Review it the way you would review a colleague's pull request that is about to go live for thousands of patients.

## Set up the pull request (about 15 minutes)

Start from an up-to-date `main` branch and run:

```
git checkout main
git pull
git checkout -b week6-whatsapp
git apply week6/agent-change.patch
git add -A
git commit -m "Add WhatsApp self-service for patients"
git push -u origin week6-whatsapp
```

On GitHub, open a pull request from `week6-whatsapp` into `main`. Copy the title and description from `week6/pr-description.md`.

**Do not run `pip install -r requirements.txt` yet.** Step 2 of the assignment asks you to check every new dependency first. You can run the tests with the packages you installed in Week 5: `python -m pytest -v`.

If `git apply` fails because you changed the same files in Week 5, run `git apply --3way week6/agent-change.patch` and fix the conflicts, or ask in #sc-help.

---

*All people and messages are fictional and created for this course.*
