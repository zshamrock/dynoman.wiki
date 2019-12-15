One of the unique features of the manager is the ability to run a "foreign" query.

Below is an explanation of how to use them.

## Sample data structure

All the examples below will be explained on top of the following 2 tables:

### Games

|Id|StartTimestamp|EndTimestamp|...|Sessions|
|--|--------------|------------|---|--------|

- `Id` - partition/hash key
- `StartTimestamp` - sort/range key

### Sessions

|Id|StartTimestamp|EndTimestamp|...|
|--|--------------|------------|---|

- `Id` - partition/hash key
- `StartTimestamp` - sort/range key

### Shots

|TeamId|Timestamp|...|
|------|---------|---|

- `TeamId` - partition/hash key
- `Timestamp` - sort/range key

In the `Games` table, `Sessions` attribute is the list of session ids that belong to that corresponding game.

