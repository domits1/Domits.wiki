Met programmeren is het belangrijk om goed na te denken. Hierbij een opzet voor het delen en structureren van issues.

Before sharing a problem/bug/issue, please provide the following (this can be in Dutch or English):

Expected situation:
I expected ….

Actual situation:
What seems to happen is …

Steps to reproduce:
- pull branch
- check these files
- check these lines of code

What I researched so far:

Possibilities I see:

Please advise.



Debugging template


### Example Usage

```plaintext
# Debugging Template

## Issue Summary
App crashes when saving a record with a long description.

## Context
- OS: Windows 10
- Software Version: 1.2.3
- Environment: Production

## Code Snippet
```java
public void saveRecord(Record record) {
    if (record.getDescription().length() > 1000) {
        throw new IllegalArgumentException("Description too long");
    }
    // Saving logic
}
