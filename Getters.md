# GetUserName()

_This Function Don't Receive Any parameter_

_This Function returns the name of the User_

example how use it

```
namespace BankSystem
{
    class Program
    {
        static void Main(string[] args)
        {
            User user1 = new User("User Name", 1, 0.0); // will create the var "user1" with name "User Name", With the account number "1" and "0.0" of balance
            Console.WriteLine(user1.GetUserName());
        }
```

* Related Functions: [SetUserName](https://github.com/VictorMacielGhost/BankSystem/wiki/Setters/#SetUserName)

***


# GetUserBalance()

_This Function Don't Receive Any parameter_

_This Function returns the balance of the User_

example how use it

```
namespace BankSystem
{
    class Program
    {
        static void Main(string[] args)
        {
            User user1 = new User("User Name", 1, 0.0); // will create the var "user1" with name "User Name", With the account number "1" and "0.0" of balance
            Console.WriteLine(user1.GetUserBalance());
        }
```

* Related Functions: [SetUserBalance](https://github.com/VictorMacielGhost/BankSystem/wiki/Setters/#setuserbalancedouble-balance)