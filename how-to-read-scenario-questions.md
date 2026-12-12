# How to read scenario questions

The Professional exam rarely asks what a feature does. It describes a running system, something that changed, and a few measurements, and asks what you do. This page is my own method for those items, not an official one.

[Back to overview](README.md)

## How an item is built

Every item has three parts:

- **The situation:** a system, and what changed.
- **The evidence:** what a trace, a number or a test result shows.
- **The task:** usually the last sentence. It decides which answer is right.

Watch the task words. *Best* asks for the action that fixes the cause behind the evidence. *First* is about order: a good action can still come too early. *Most directly* asks for the action that closes exactly this path, not a general improvement.

## Four steps

1. **Read the last sentence first.** Now you know what you are looking for.
2. **Mark the evidence:** every number, trace and test result. Also note what the team has already tried, because an answer that repeats it is rarely right.
3. **Name the cause in your own words before you read the options.** Otherwise four reasonable options pull you in four directions.
4. **Hold each option against that cause.** The right one removes the cause; the others treat a symptom or solve a different problem.

## Four kinds of wrong answers

Wrong options are rarely nonsense. They are reasonable actions for a different situation. Most fall into one of four groups:

| Kind | Example |
|---|---|
| More of the same | More retries when retries are the problem |
| The bigger hammer | A stronger model or a stricter prompt when the cause is in the data or the code |
| Right action, wrong place or time | Logging detects but does not prevent; a fix before the cause is known |
| Swapping one problem for another | Turning off a check that blocks too much, so nothing is checked |

A useful habit: for each wrong option, finish the sentence "this would be right if ...". If the scenario says that condition is already met, or doesn't apply, the option is out. The explanations in the [sample questions](sample-questions.md) are written exactly this way.

## Time

Seventy items in 120 minutes is about 100 seconds per item. Long scenarios take longer, short ones less. If you can't decide an item within two minutes, pick your best answer, note it if the exam software lets you mark items for review, and move on.

## Multiple response items

Each item says how many answers to select. Treat each option as a true-or-false statement about this scenario, and look for two options that address two different findings in the evidence. Two options that fix the same thing are rarely both right.
