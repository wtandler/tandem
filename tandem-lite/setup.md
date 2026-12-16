# Set up a project

This takes one project, five files and three answers. The steps are written for projects in the
GitHub Copilot app. Another assistant can follow them if it has a project that keeps files,
separate sessions and a choice of model.

## 1. Create the project

In the GitHub Copilot app, create a project. A project does not need a repository, so you can
skip that step. Projects are in public preview, and GitHub says they may change
([Working with projects](https://docs.github.com/en/copilot/how-tos/github-copilot-app/working-with-projects)).

## 2. Add the files

Add these five files to the project's Library (the Library tab, then Add):

- `tandem-lite/instructions.md`, the rules.
- `tandem-lite/memory/brief.md`, `plan.md`, `decisions.md` and `lessons.md`, the working memory.

GitHub documents instructions for the whole app and for a repository, but no instruction field
for a single project
([Customizing the app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app)).
So the rules go in the first message and stay in the Library as a file. GitHub also does not say
whether the assistant can change a file you added. If it cannot, the rules tell it to save
numbered copies (brief-2, brief-3), and the highest number is current.

## 3. Send the first message

Paste the whole of `tandem-lite/instructions.md`, then add:

> Follow these rules for all work in this project. Read the memory files in the Library. Then
> ask me these three questions, draft the brief from my answers, and wait for me to approve it:
> 1. What is the goal, who is it for, and how will you judge it finished, by when?
> 2. Which sources may the work rely on, and which are off limits?
> 3. Beyond spending money, speaking for you and anything that cannot be undone, what else must
>    come to you before it happens?

The answers fill the brief: the goal and how it will be judged, the sources and what is off
limits, and what needs your approval. If nothing else needs it, say so. Read the drafted
brief, change what is wrong, and say when it is right. The assistant then proposes a task list
and waits for your approval.

## The fact check

Each fact and figure is checked by a model from a different AI company, in a separate session.
The Copilot app lets you choose the model for a session, and shows which model wrote a response
when you hover over it
([Choosing a model](https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model)).
GitHub lists models from several companies; which ones you see depends on your Copilot plan and
your organization's settings. Choose the model by name for both the working session and the
checker, so their main models come from different companies. If the app chooses models for you, you
cannot be sure of that. GitHub notes that the model shown is the main agent's, not that of any
helper agents it used, and a project can start sessions of its own. So ask the checker to do the
check itself rather than hand it to helpers, and open each working session from the Overview and
hover over a response to see its model. If you cannot tell which model did the writing, the check
cannot be shown to come from a different model, so the task stays unverified until you can. With
only one company's models, use a different model from that company; the result is labelled weaker.
With only one model, the check cannot run, and tasks stay unverified.

## What keeps the rules

Nothing enforces these rules. They are instructions to the assistant, with no test gate or branch
protection behind them, so an assistant can skip one without anything stopping it. Read the
evidence for each finished task yourself before anything leaves the project. The project's
Overview lists decisions, reviews and permission requests that need your input; check it when you
return.
