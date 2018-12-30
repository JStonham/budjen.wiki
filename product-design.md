# Product Design

# Print Transactions (`budjen print`)

Print a list of transactions in chronological order containing type, description, monetary value and date.

Transactions printed come from previously entered transaction data.

## Example

```
budjen print
```

```
CREDIT, Pocket Money, £2.50, 2013-11-04
CREDIT, Paper Round, £23.00, 2014-03-17
DEBIT, Dog, £7000.00, 2015-09-30
DEBIT, Dog toys, £15.49, 2015-10-02
CREDIT, Poker winnings, £800.00, 2017-05-15
DEBIT, Train Ticket, £123.30, 2017-07-16
CREDIT, Dress Refund, £29.99, 2017-09-28
DEBIT, Lottery Ticket, £3.00, 2017-12-21
CREDIT, Lottery winnings, £56000.00, 2017-12-25
CREDIT, TV Appearance, £1000.00, 2018-01-01
DEBIT, Skiing holiday, £5100.00, 2018-01-28
CREDIT, Book Deal, £5000.00, 2018-02-28
DEBIT, Blue Audi, £40000.00, 2018-04-03
DEBIT, Small Yacht, £59000.99, 2018-05-07
CREDIT, Let flat, £4200.00, 2018-06-08
DEBIT, Plastic Surgery, £25000.00, 2018-06-13
```

# No Commands

If `budjen` is called without an argument, print the help message.

# Invalid Commands

If `budjen` is called with an invalid command, print an error message that includes a hint on how to get help.

## Example

```
budjen sakjeabvkjeanb
```

```
budjen 'sakjeabvkjeanb' is not a budjen command. See 'budjen help'.
```

# Help Command (`budjen help`)

Print the help message, which should include common budjen commands and explanations.

## Example

```
budjen help
```

```
These are the commands available in budjen:

   print - Prints a list of transactions.
   add - Adds a new transaction.
        --credit
        --debit
        --description "any words"
        --amount 1200 [£12.00. Can be any positive value.]
```

# Adding Transactions (`budjen add`)

Adds a transaction using the following mandatory flags:

```
--credit [The transaction is a credit type]
--debit [The transaction is a debit type]
--description "skiing holiday" [The transaction is for a skiing holiday]
--amount 234500 [The amount is £2345.00. The amount can only be a positive value.]
```

The current date will be automatically set for each transaction.

## Example

```
budjen add --debit --description "holiday" --amount 234500
```

```
budjen add --debit --description "holiday"

Error: 'budjen add' called without required parameter: '--amount'
```

![product design](https://user-images.githubusercontent.com/38816254/49899590-06d30200-fe54-11e8-86c7-a907aa1339cc.jpg)