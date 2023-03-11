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

_That concatena the date current._ - [Fonte 1](https://www.enjoysharepoint.com/get-current-date-in-power-apps/) / [Fonte 2](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-datetime-parts) <br>
"Data " & Day( Now() ) & "/" & Month( Now() ) & "/" & Year( Now() ) <br>

_That returns the current date._ - [Fonte 1](https://www.enjoysharepoint.com/get-current-date-in-power-apps/) / [Fonte 2](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-datetime-parts) <br>
Today() <br>

_Format date item ThisItem from a gallery_ - [Fonte](http://bret-tech.com/formatting-dates-in-power-apps/) <br>
Text(ThisItem.Data, "[$-pt-BR]dd/mm/yyyy") <br>
