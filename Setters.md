# SetUserName(string name)

|Params|Explain|
:------|:-----:|
|name|The Name to change|

_This Function return 0 if the name lenght if less than 3 characters_

_This Function return 1 if the name has been changed_

_This Function Will TRIM The "name" parameter_

How use it

```
namespace BankSystem
{
    class Program
    {
        static void Main(string[] args)
        {
            User user1 = new User("User Name", 1, 0.0); // will create the var "user1" with name "User Name", With the account number "1" and "0.0" of balance
            user1.SetUserName("Victor"); // Will Change the name of the user1 to "Victor"
        }
```

* Related Functions: [GetUserName](https://github.com/VictorMacielGhost/BankSystem/wiki/Getters/#GetUserName)

***

# SetUserBalance(double balance)

|Params|Explain|
:------|:-----:|
|balance|The balance to add|

_This Function return 0 if the balance is equal to 0_

_This Function return 1 if the balance has been changed_

How use it

```
namespace BankSystem
{
    class Program
    {
        static void Main(string[] args)
        {
            User user1 = new User("User Name", 1, 0.0); // will create the var "user1" with name "User Name", With the account number "1" and "0.0" of balance
            user1.SetUserBalance(500); // Will Change the balance of the user1 to "500"
        }
```

* Related Functions: [GetUserBalance](https://github.com/VictorMacielGhost/BankSystem/wiki/Getters/#GetUserBalance)

***

# SetUSerAccountNumber(int accountnumber)

|Params|Explain|
:------|:-----:|
|accountnumber|The Account Number to add|

_This Function returns 0 if the accountnumber is less than 1_

_This Function only can be used inside the mother-class_

__**WARNING: This Function have one error of typo, "USer"**_

* Related Functions: [AccountNumber](https://github.com/VictorMacielGhost/BankSystem/wiki/Auto-properties/#AccountNumber)

