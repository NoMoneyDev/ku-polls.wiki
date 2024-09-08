## Iteration 1 & 2 Domain Model

![Iteration 1 & 2 Domain Model](https://github.com/NoMoneyDev/ku-polls/blob/iteration2/.images/Iteration1.png)


## Iteration 3 Domain Model

![Iteration 3 Domain Model](https://github.com/NoMoneyDev/ku-polls/blob/main/.images/Iteration3.png)

```python
def votes(choice: Choice): -> int
    '''
    Return the total number of votes for the choice
    '''
    return Vote.objects.filter(choice=choice).count()
```