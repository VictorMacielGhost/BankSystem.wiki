# MakeDeposit(double desposit)

Params|Explain|
:------|:-----:|
|desposit|The balance to add by Deposit|

_This Function returns 0 if the deposit is less than 1_

_This Function return 1 if the balance has been changed_

_This Function Will [Will show the stats](https://github.com/VictorMacielGhost/BankSystem/wiki/Class-Functions/#ShowUserStats) of the User_

How to use it

```
namespace BankSystem
{
    class Program
    {
        static void Main(string[] args)
        {
            User user1 = new User("User Name", 1, 0.0); // will create the var "user1" with name "User Name", With the account number "1" and "0.0" of balance
            user1.MakeDeposit(100);
        }
    }
}
```

_**WARNING: This function have a parameter typo error: "desposit" Should be"deposit"**_


* Related Functions: [MakeWithdrawal](https://github.com/VictorMacielGhost/BankSystem/wiki/Class-Functions/#MakeWithdrawal)
* Related Functions: [ShowUserStats](https://github.com/VictorMacielGhost/BankSystem/wiki/Class-Functions/#ShowUserStats)

***

# MakeWithdrawal(double withdrawal)
Params|Explain|
:------|:-----:|
|withdrawal|The Amount to withdrawal|

_This Function returns 0 if the deposit is less than 1_

_This Function return 1 if the balance has been changed_

_This Function Will [Will show the stats](https://github.com/VictorMacielGhost/BankSystem/wiki/Class-Functions/#ShowUserStats) of the User_

How to use it

```
namespace BankSystem
{
    class Program
    {
        static void Main(string[] args)
        {
            User user1 = new User("User Name", 1, 0.0); // will create the var "user1" with name "User Name", With the account number "1" and "0.0" of balance
            user1.MakeWithdrawal(100);
        }
    }
}
```

* Related Functions: [ShowUserStats](https://github.com/VictorMacielGhost/BankSystem/wiki/Class-Functions/#ShowUserStats)
* Related Functions: [MakeDeposit](https://github.com/VictorMacielGhost/BankSystem/wiki/Class-Functions/#MakeDeposit)

***

# ShowUserStats()

_This Function Don't Receive any parameter_

_This Function Don't Return Any Specific Value_

_This Function Will Write The Text in the Console

This Function Will Show All The Stats of the user (Name, Account Number, Balance)

* Related Functions: [ToString](https://github.com/VictorMacielGhost/BankSystem/wiki/Class-Functions/#ToString)

***

# ToString()

_This Function is one override_

_This Function Return the string of the class_


* Related Functions: [ShowUserStats](https://github.com/VictorMacielGhost/BankSystem/wiki/Class-Functions/#ToString)