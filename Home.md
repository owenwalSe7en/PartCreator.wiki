 # Welcome to the PartCreator wiki!

 My other wiki login got lost so I will be picking the documentation effort up here. Good luck to me

 
## Part Creator Reformat Effort Goals:
1. **Create a readable and working class system that increases overall functionality**
2. **Perform all unit testing to account for edge cases**
3. **Provide proper documentation, readable code, comments, and procedures**
4. **Potential for aesthetics once the above are taken care of ie. Figma tkinter windows**

## Program Notes
- **7/10/2024**
  - Dealing with some troubles today in the TCI wiki but that won't stop my progress on PartCreator which has been mostly positive and quick to transpire.
  - I expect the program will be 100% complete by the end of next week but I want a barebones version on my boss's desk in less than 3 days including today. This should be easy as I only have to finish the pywinauto looping of the Overwrite operation and perform some input testing for the sheet name. 
  - If I have time (probably will) I will get a headstart on input testing for the file data. 
- **7/11/2024**
  - Made a lot of progress on the functionality front yesterday and tested 2/3 operations (Delete and Create). Today I will test the Overwrite function and start cleaning up the code (making methods more readable and adding comments)
  - Might have a meeting with the boss and discuss unit testing or function testing. The demo is next Mon and I feel really confident. Pretty sure I could just give it to them now but I still need to test more. 
  - just went over current program and I see some issues that are pretty hard to fix. Specifically, the recursive reconnecting function is messing with pywinauto and its functionality. I think a solution would be adding a message box to ensure the erp system is running parallel to the program and throw away the existing reconnecting method.
- **7/12/2024**
  - Today I will continue the overall testing effort using a new testing framework. Here is what I'm looking at:
    - Ensuring that when trying to reconnect, the program sends the messagebox and terminates
    - Testing all the input validation for file information (sheets, columns, rows, file)
    - Testing out the blank option and all validation for label information
    - Experimenting with creating pre-existing parts and overwriting/deleting non-existing parts
  - In addition, I will continue drafting the procedure
  - Also, I will be revising the comments I make to have a more professional look and tone


