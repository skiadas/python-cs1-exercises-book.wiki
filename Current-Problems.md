Ashley's workflow:

  - When discussing a problem, include the name of the assignment (e.g., HW1) and the problem number. Then briefly describe what needs to be fixed.
  - If something feels "issue-worthy" then set it up at [Issues](https://github.com/skiadas/python-cs1-exercises-book/issues) otherwise edit this page.
  - Solve the exercises in the "assignment" view. But for each exercise, also take a quick glance at the book view.
  - DO NOT worry about the "practice" assignments. Just solve the exercises in HW1, HW2, ..., HW10 and let us know of anything that needs to be fixed or improved.
  - [Link to site](https://35.173.185.208.nip.io/)

## HW1 

- [X] Images too big

- [X] HW1 Question 7: The instructions say "(i.e., the value of x&lt;sup&rt;2&lt;/sup&rt;).". I’m not sure if it’s supposed to show x squared or not, but if it is, it might need to use & gt ; instead of &rt; to display correctly. Right now it just shows the raw text.




## HW2

- [X] HW2 Question 4: I am adding this to the Wiki because the test cases can fail even when your output looks correct at first glance. The problem asks you to round a float to a certain number of decimal places based on user input. At first, I used f"{decimal:.{precision}f}", which worked in most cases. However, when the precision is 0, Python prints whole numbers like 1 or 19 instead of 1.0 or 19.0, which causes hidden test case failures. This happens because Python automatically strips off the .0 when formatting whole numbers.
To fix this, I added a conditional that checks if the precision is zero. If it is, I round the number and then format it with one decimal place using f"{round(decimal):.1f}" to make sure the .0 is included. For all other cases, I just format normally with f"{decimal:.{precision}f}". After making this change, I passed 100% of the tests. This could be improved by updating the platform’s test cases or instructions to mention the .0 requirement explicitly. Right now, the issue is not obvious unless you look closely at the hidden test outputs, so adding a note or example in the prompt would help prevent confusion.
Here is the code that worked for me:

![Screenshot 2025-07-01 110413](https://github.com/user-attachments/assets/6521e019-f830-42de-86e8-d77dd51a7952)

## HW3
- [X] While working on HW3, I went back to Question 1 and purposely removed a few parentheses from the code to see if it would affect my overall current score for the assignment. I noticed that although my score for that specific question dropped to 0, the overall score at the top of the page did not change at all. It seems like only the score for the individual question updates, not the running total. I'm not sure if this is intended behavior or a bug, but I wanted to document it in case it affects grading accuracy or tracking progress.


## HW4
No issues specific to HW4!

## HW5
- [X] While completing HW5 Questions 12 and 13, I noticed that the results table displayed two single quotes ('') for both the actual and expected values, even though the function passed all tests. Initially, this looked like a missing output or a broken test. I later realized this just means no output was printed. To avoid confusion, it might be helpful if the interface displayed a message like “No output expected” instead of empty quotes.

![Screenshot 2025-07-08 131624](https://github.com/user-attachments/assets/7892ca19-418f-4e98-8206-a80278af65b7)
![Screenshot 2025-07-08 131638](https://github.com/user-attachments/assets/6f1c934b-d51d-45d8-8277-64dd382c74a5)


## HW6
- [X] On HW6 Question 2, the print_reverse() function is supposed to print each item in a list in reverse order and return None. At first, I was unsure if the None return value was correct because nothing visibly showed up after running the code. It might be helpful to clarify in the instructions that the function is meant to only print the output and not return anything. This could help avoid confusion and prevent students from accidentally adding a return statement.


- [X] On HW6 Question 10, once the loop finishes interleaving the two lists, I found that the rest of the longer list can be added using list slicing. Instead of looping again, you can use L1[min_length:] or L2[min_length:] to grab the remaining items. This made the code shorter and cleaner. It might be helpful to mention this in the instructions or as a tip for simplifying the second half of the function.

## HW7 
- [X] There is a big issue with Question 17 on HW7 that needs checked out first out of all the issues. I posted this under the Issues tab.

## HW8
- [X] I am posting this for HW8 Question 10 because the part that asks you to explain why two strings are not anagrams was a little confusing at first. The instructions mention checking whether the strings have the same character sets or the same frequencies, but they do not explain how to structure that logic clearly. What helped me was first checking if sorted(str1) == sorted(str2) to see if the strings were actual anagrams. If they were not, I then checked if set(str1) == set(str2) to see if they had the same characters. If the sets were different, I printed that they do not have the same character sets. If the sets were the same but the sorted strings were still different, I printed that they do not have the same character frequencies. This approach helped me pass all test cases. I think the question could be made clearer by briefly explaining in the decision process in the instructions something like “If the strings are not anagrams, check if their character sets match. If not, report a character set difference. If they do match, report a frequency difference.” That would help make the expectations easier to understand.

## HW9
- [X] HW9 Questions 9-13, cannot pass the problems. Check Issues for details, but something might be wrong on the backend/with the grader.

## HW10

HW10 Question 15: See issue that was posted on main Issues page.