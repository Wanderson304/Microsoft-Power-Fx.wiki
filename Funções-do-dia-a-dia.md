**Funções do dia a dia**

_Grab one of the User() function name_ - [Fonte](https://www.spguides.com/powerapps-get-current-user-email/)<br>
"Olá " &  First(Split(User().FullName, " ")).Result

_Get First name of user_ - [Fonte](https://www.spguides.com/powerapps-get-current-user-email/)<br>
"Olá " & First(Split(User().FullName, " ")).Value

_Get first and last username - [Fonte](https://powerusers.microsoft.com/t5/Building-Power-Apps/User-FullName-lastname-firstName/td-p/1456741) <br>
"Seja bem-vindo " & First(Split(User().FullName, " ")).Value & " " & 
Last(Split(User().FullName, " ")).Value