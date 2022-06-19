# User(string username, int accountnumber, double balance = 0.0)

This Function Is A Constructor Function.

|Params|Explain|
:------|:-----:|
|username|Will Set the name of the user|
|accountnumber|Will Set the Account Number of the user|
|balance|Will Set the Balance of the account (Opctional)

This Function doesn't Result any specific value

example how use it

```
namespace BankSystem
{
    class Program
    {
        static void Main(string[] args)
        {
            User user1 = new User("User Name", 1, 0.0); // will create the var "user1" with name "User Name", With the account number "1" and "0.0" of balance
            user1.ShowUserStats();
        }
```

_You Can't Create one object with the name less than 3 characters._

_Pay attention : The AccountNumber Might be More than 0_

* Related Functions: This Function Doesn't Have any related function