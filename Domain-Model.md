# Domain Model


## Iteration 1 Domain Model
<img width="987" alt="Screenshot 2567-08-29 at 21 30 36" src="https://github.com/user-attachments/assets/9e23d1d3-fb67-4c4b-af19-b89e4f965a5d">


- `Question` This represents a poll question that users can vote for, there are attributes such as question_text and pub_date.
it has a method called was_published() to check whether the question is recently published.

- `Choice` This represents a choice the users can vote for in each question. it is related to the Question and has the attributes like choice_text, votes, and question.

## How to use vote model

<img width="893" alt="Screenshot 2567-09-03 at 14 17 03" src="https://github.com/user-attachments/assets/f8d7e0de-eb68-43af-96e3-f39321ba7c3f">


def votes(choice: Choice): --> int:
     """Return the total number of votes for a choice."""
     return Vote.objects.filter(question = choice.question).count()


     
