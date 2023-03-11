**Funções e Formulas do dia a dia**


**User**

_Grab one of the User() function name_ - [Fonte](https://www.spguides.com/powerapps-get-current-user-email/)<br>
"Olá " &  First(Split(User().FullName, " ")).Result

_Get First name of user_ - [Fonte](https://www.spguides.com/powerapps-get-current-user-email/)<br>
"Olá " & First(Split(User().FullName, " ")).Value

_Get first and last username - [Fonte](https://powerusers.microsoft.com/t5/Building-Power-Apps/User-FullName-lastname-firstName/td-p/1456741) <br>
"Seja bem-vindo " & First(Split(User().FullName, " ")).Value & " " & 
Last(Split(User().FullName, " ")).Value

_Get the user's first and last name. With the 1st letter capitalized_ <br>
"Seja bem-vindo " & Proper(First(Split(User().FullName, " ")).Value ) & " " & 
Proper(Last(Split(User().FullName, " ")).Value)

**Date**

_That returns the current date._ - [Fonte](https://www.enjoysharepoint.com/get-current-date-in-power-apps/) <br>
Today() <br>
