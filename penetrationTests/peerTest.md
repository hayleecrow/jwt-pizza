# JWT Pizza Penetration Test Report

- **Peer 1:** Haylee Crow ([pizza.habitstracker.click](pizza.habitstracker.click))
- **Peer 2:** Ethan Cox ([pizza.ethancox.click](pizza.ethancox.click))

**Severity scale:** 0 Unsuccessful, 1 Low, 2 Medium, 3 High, 4 Critical

## Self attacks

### Peer 1 (Haylee)

#### Attack 1

| Item           | Result                                                            |
| -------------- | ----------------------------------------------------------------- |
| Date           | 12 - 5 - 2026                                                     |
| Target         | pizza.habitstracker.click                                         |
| Classification | Broken Access Control                                             |
| Severity       | 3                                                                 |
| Description    | Curl command to service allowed me to login without a password    |
| Images         | ![Screenshot of terminal with curl command and output](image.png) |
| Corrections    | Make a null password fail getUser in backend                      |

#### Attack 2

| Item           | Result                                                                                                                                               |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | 12 - 7 - 2026                                                                                                                                        |
| Target         | pizza.habitstracker.click                                                                                                                            |
| Classification | Broken Access Control                                                                                                                                |
| Severity       | 3                                                                                                                                                    |
| Description    | Unauthenticated users can query the service and delete a franchise if they know the franchise id (which they can also obtain without authentication) |
| Images         | ![Terminal showing the franchise was deleted when unauthenticated](image-1.png)                                                                      |
| Corrections    | Added auth check to delete franchise call in service                                                                                                 |

#### Attack 3

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | 12 - 7 - 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Target         | pizza.habitstracker.click                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Classification | Injection                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Severity       | 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Description    | The update-user endpoint built its SQL `UPDATE` statement by splicing the submitted name and email directly into the query text instead of using parameters. Logged in as my own account and editing only my own name field, I set it to a value ending in `' WHERE id=<victim id> -- `, which closed the string early, replaced the query's `WHERE` clause with the victim's id, and commented out the rest. The request still targeted my own account's endpoint and returned success, but it silently overwrote the victim test account's name and email instead of mine. |
| Images         | ![Victim account's name and email overwritten by an edit submitted against my own account](image-2.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Corrections    | Rewrote the query to use parameterized placeholders (`?`) for every value, including the id in the `WHERE` clause, instead of concatenating them into the SQL string.                                                                                                                                                                                                                                                                                                                                                                                                        |

#### Attack 4

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Date           | 12 - 7 - 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Target         | pizza.habitstracker.click                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Classification | Broken Access Control                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Severity       | 2                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Description    | The create-order endpoint trusted the `price` sent by the client for each pizza instead of looking up the real menu price. After placing a normal order through the website, I copied the order request from DevTools, edited the `price` field in each item down to 0.0001, and resent it from the Console with my real auth token. The server accepted it and created the order at the fabricated price, letting a diner pay almost nothing for any pizza. |
| Images         | ![Console showing the resent order request with a tampered price and the server's success response confirming the order at that price](image-3.png)                                                                                                                                                                                                                                                                                                          |
| Corrections    | `addDinerOrder` now looks up each item's real price from the menu table by its menuId and uses that instead of the price supplied in the request; the client-sent price is no longer read or stored.                                                                                                                                                                                                                                                         |

#### Attack 5

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | 12 - 7 - 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Target         | pizza.habitstracker.click                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Classification | Broken Access Control                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Severity       | 2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Description    | The user table had no uniqueness constraint on email. I registered an attacker account, then a second, victim account with a different email. Logged in as the attacker, I used Edit user to change the attacker's own email to the victim's exact email, creating two accounts sharing one address. I then tried logging in with the victim's email and the victim's real, correct password and was rejected with "unknown user" — the login lookup only ever matched the attacker's row, locking the real victim out of their own account using fully correct credentials. |
| Images         | ![Login attempt with the victim's correct email and password rejected as "unknown user" after the attacker set their own email to match it](image-5.png)                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Corrections    | Added a UNIQUE constraint on user.email (applied to existing databases via a startup migration), and addUser/updateUser now catch the resulting duplicate-key error and return a clean "email already in use" message instead of letting a second account ever claim an email already in use.                                                                                                                                                                                                                                                                                |

### Peer 2 (Ethan)

#### Attack 1

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 2

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 3

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 4

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 5

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

## Peer attacks

### Peer 1 attacks on Peer 2 (Haylee's attacks)

#### Attack 1

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 2

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 3

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 4

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 5

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

### Peer 2 attacks on Peer 1 (Ethan's Attacks)

#### Attack 1

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 2

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 3

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 4

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

#### Attack 5

| Item           | Result |
| -------------- | ------ |
| Date           |        |
| Target         |        |
| Classification |        |
| Severity       |        |
| Description    |        |
| Images         |        |
| Corrections    |        |

## Combined summary of learnings

_Write together._
