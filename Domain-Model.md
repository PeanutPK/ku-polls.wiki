## Iteration 1 Domain Model UML
![Domain Model For Iteration 1](https://raw.githubusercontent.com/PeanutPK/ku-polls/main/images/domain_model_iter1.png)

## Iteration 2 Domain Model UML
![Domain Model For Iteration 2](https://raw.githubusercontent.com/PeanutPK/ku-polls/main/images/domain_model_iter2.png)
- add end_date for polls

## Iteration 3 Domain Model UML
![Domain Model For Iteration 3](https://raw.githubusercontent.com/PeanutPK/ku-polls/main/images/domain_model_iter3.png)
- add a login for visitors and votes for authenticated user
```py
    def votes(choice: Choice) -> int:
        """Return the total number of votes for a choice."""
        return Vote.objects.all().count()
```