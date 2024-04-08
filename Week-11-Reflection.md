## Summary

This week was a week of bug fixing, for starters there was an issue where the contrast mode button was overlapping with the website prompt on the password manager page once you login so I had to reformat the entire page and change the size of the button on that page in order to properly format it (a before and after is shown below). The next bug I had to fix was that when the contrast mode was set on the login page it wasn't properly carrying over to the password manager page, this was a much easier fix than the last one I just had to make sure the style sheet was getting properly saved. The last major bug that needed to be fixed had to do with the MFA where suddenly verification codes just stopped properly working, I could not figure out why it was happening for multiple hours until I realized that for some reason the text box where you pasted the code accidentally had a spacebar input stored by default, this was easily fixed.

Outside of bug fixes I also reformatted the email that contains the verification code, this was just done because the current one was very barebones and didn't look very good. A before and after can be seen below

**Before**

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/5f4cffec-9b21-4176-9466-ec375dfbb917)

**After** 

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/b156f0fc-1064-476c-91a0-f8e056a11e27)

**Before**

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/adaf402a-9d3b-4a98-b30e-a2b625e9dedf)

**After**

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/3105b621-71b1-4e16-bfe5-553f8360a7fc)

## Issues

The main issues I had were fixing the gui in order to make room for the contrast button took a lot more time than I initially thought, and I ended up needing to try to fix it in multiple different ways to find the solution I ended up with (which was make a new button and format the gui around it). The other main issue I encountered was just from me being stupid and not realizing I had left a space in the default field for the verification code.

## Skills acquired/strengthened

* Improved understanding of pyqt5 gui 

* Had to brush up on my html to properly format the email for the verification code

## Impact on next week

This week has worked as an enabler for next week as now I am at the point where everything that is currently implemented is working exactly as planned with no major issues so everything should be all set for me to proceed with sprint as planned.
