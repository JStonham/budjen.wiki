The object is to persist the list of transactions between different instances of the application.

- `Application`:
    - validate
    - convert to transaction
    - pass transaction to `TransactionAppender`
- `TransactionAppender`:
    - Call the `TransactionRepository` to get a `String` of JSON.
    - Convert the `String` into a `List<Transaction>` by calling `JsonInterpreter`.
    - Add the new transaction to this `List<Transaction>`.
    - Give this `List<Transaction>` to Application to print.
    - Convert the appended `List<Transaction>` to a `String` of JSON again by calling `JsonInterpreter`.
    - Give this `String` to the `TransactionRepository` again to write to disk.
- `JsonInterpreter`:
    - `String transactionsToString(List<Transaction)`. Get JSON `String` from `TransactionRepository`. Acceptance test is a `String` in the correct JSON format below.
    - `List<Transaction> stringToTransactions(String)`. Get `List<Transaction>` from `TransactionAppender`. Acceptance test is list of transactions with correct components.
JSON `String` example format:

``` json
{
  "transactions": [
    {
      "type":"DEBIT",
      "description":"Plastic Surgery",
      "money":-2500000,
      "date":"2018-06-13"
    },
    {
      "type":"CREDIT",
      "description":"Let Flat",
      "money":420000,
      "date":"2018-06-08"
    }
  ]
}
```

- `TransactionRepository`:
    - `String findStoredJson()` if not found create new JSON file `{}`, if not valid JSON `throw new RuntimeException("Contact the developer at example.com")`.
    - `void storeJson(String json)`. Save to `~/.config//budjen/transactions.json`.  If file not found `throw new RuntimeException("Contact the developer at example.com")`.

![json interpreter](https://user-images.githubusercontent.com/38816254/50546186-67678a80-0c1b-11e9-9405-dd3ebb25cea0.jpg)
![add and print transactions](https://user-images.githubusercontent.com/38816254/50546196-98e05600-0c1b-11e9-89e5-17b159705354.jpg)

## Acceptance Criteria

1. Given I have not yet used the application, when I run `budjen print` then I expect no transactions.
1. Given I have not yet used the application and I provide a transaction, when I run `budjen add` then I expect transaction to be saved.
1. Given I have previously used the application, when I run `budjen print` then I expect a list of transactions.
1. Given I changed the JSON file to be rubbish, when I run `budjen print` then I only expect a message telling me to contact the developer.