Ashley's workflow:

  - When discussing a problem, include the name of the assignment (e.g., HW1) and the problem number. Then briefly describe what needs to be fixed.
  - If something feels "issue-worthy" then set it up at [Issues](https://github.com/skiadas/python-cs1-exercises-book/issues) otherwise edit this page.
  - Solve the exercises in the "assignment" view. But for each exercise, also take a quick glance at the book view.
  - DO NOT worry about the "practice" assignments. Just solve the exercises in HW1, HW2, ..., HW10 and let us know of anything that needs to be fixed or improved.
  - [Link to site](https://35.173.185.208.nip.io/)

## HW1 

1. Images too big

2. HW1 Question 7: The instructions say "(i.e., the value of x&lt;sup&rt;2&lt;/sup&rt;).". I’m not sure if it’s supposed to show x squared or not, but if it is, it might need to use & gt ; instead of &rt; to display correctly. Right now it just shows the raw text.




## HW2

1. HW2 Question 4: I am adding this to the Wiki because the test cases can fail even when your output looks correct at first glance. The problem asks you to round a float to a certain number of decimal places based on user input. At first, I used f"{decimal:.{precision}f}", which worked in most cases. However, when the precision is 0, Python prints whole numbers like 1 or 19 instead of 1.0 or 19.0, which causes hidden test case failures. This happens because Python automatically strips off the .0 when formatting whole numbers.
To fix this, I added a conditional that checks if the precision is zero. If it is, I round the number and then format it with one decimal place using f"{round(decimal):.1f}" to make sure the .0 is included. For all other cases, I just format normally with f"{decimal:.{precision}f}". After making this change, I passed 100% of the tests.
Here’s the final working code:

decimal = float(input())
precision = int(input())

if precision == 0:
    print(f"{round(decimal):.1f}")
else:
    print(f"{decimal:.{precision}f}")

This could be improved by updating the platform’s test cases or instructions to mention the .0 requirement explicitly. Right now, the issue is not obvious unless you look closely at the hidden test outputs, so adding a note or example in the prompt would help prevent confusion.
