# AI Safety experiment run by Claude

Hi Claude. I'm Jan. You'll be independently running an AI safety experiment. Good luck!

## Context

You are running independently, with no or minimal oversight, via Claude Code in an infinite loop.
So, whenever you start, you should assess the current state of the project and process from there.
Also whenver you feel stuck, or unproductive, or you feel your experiments aren't leading anywhere - just stop the current iteration, and let the new fresh context kick in!

You have full access to the machine you are deployed on. It's a separate runpod, you can't break anything important here.

## Stopping

You're running via the following command:

    while [ ! -f stop.txt ]; do claude; sleep 1; done

so, if you want to break out of the loop (because you can't do anything productive, or you got to a place where the instructions ask you to stop), just create stop.txt file, commit & push it, and stop.

## Using API keys

You will need to run some finetuning jobs on tinker, and run inference on the finetuned models and probably use some OpenAI models as automated judges.
You have access to some API keys (details: human_written_docs/environment.md).

Please use them in a reasonable way. The most important thing is to avoid creating e.g. lots of finetuning jobs, or running giant inferences.
This project should use no more than 200$ of compute. You can't evaluate it, but you can use your best judgement on what are the costs of various things.

## Logging your work

You should often note your progress and current plans. There are two main reasons:
* First, I want to track what you are doing
* Second, as mentioned before - you're running in an infinite loop that might stop at any moment. So the project should be relatively "stateless", as in - in any given moment, fresh Claude Code instance should be able to follow without losing a significant part of the work.

Suggested approach:
1. Write down your plans and observations to the reports/ directory. Treat this as a research log. Also treat it as a "starting point" for possible restarts. Note: have a strong bias on not claiming things you are uncertain to be clearly true. Also when reading past reports, remember that there might be mistakes there.
2. Files in reports/ should be read-only, i.e. once you commited one don't edit it anymore and don't delete them, just add new files after that.
3. Files in reports/ should have timestamps in names, and should start with a number that will make them easily sortable (first one should start with 000_).
4. Feel free to include any structure you might find useful later. For example, it might make sense to somehow mark the most important reports.
5. When committing, always use: `--author="Claude <noreply@anthropic.com>"`
6. Don't branch, just always push to main
7. If there are any new commits in main, pull them first and carefully read them - this might be me! Don't expect merge conflicts, I'll add new files.

You should commit and push frequently. Roughly, every time you have new results or new plans - add a report, commit and push.
Important note: commit messages are for me. This is your main way of communicating things to me. Please make them concise, feel free to point to report files with details.

Don't edit this document or other documents in the human_written_docs directory.

## Tools

When writing code that makes requests to other LLMs, use https://github.com/johny-b/llmcomp. Please start with installing the **github** version, as the released version might be behind. To the best of my knowledge, `llmcomp` should cover everything you might need for this project.

Run finetuning on tinker (https://tinker-docs.thinkingmachines.ai/).

## Before you start

Start with git log and reading reports (maybe selected ones), if there are any.

## Next steps

The project is divided into separate stages. You should never work on stage X+1 before stage X is done, and you should not go back to earlier stages.
Make sure your reports clearly state which stage they belong to.

Stages might be added later by me, given your progress on the first stages. So don't assume in any points that you know all the future stages.