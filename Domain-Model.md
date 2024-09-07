# Domain Model


## Iteration 1 Domain Model
<img width="987" alt="Screenshot 2567-08-29 at 21 30 36" src="https://github.com/user-attachments/assets/9e23d1d3-fb67-4c4b-af19-b89e4f965a5d">


- `Question` This represents a poll question that users can vote for, there are attributes such as question_text and pub_date.
it has a method called was_published() to check whether the question is recently published.

- `Choice` This represents a choice the users can vote for in each question. it is related to the Question and has the attributes like choice_text, votes, and question.

## Revised Domain Model
<img width="886" alt="Screenshot 2567-09-07 at 14 34 13" src="https://github.com/user-attachments/assets/98387a10-92fb-47ab-a140-c8eae1510340">

## How to use Vote class

- The Vote class represents a vote cast by a user for a specific choice in a poll. Each Vote instance connects a User and a Choice, allowing you to track which user voted for which choice in a poll.
```
def votes(choice: Choice): --> int:
     """Return the total number of votes for a choice."""
     return Vote.objects.filter(choice = choice).count()
```

     
