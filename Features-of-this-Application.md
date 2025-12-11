## 1. Add Contact

* User provides a name, phone number and email.

* The script validates the input.

* Contact is saved in a list and indexed for quick search.

## 2. View Contacts

* Shows all saved contacts.

* Compatible with manuel importation or generated contacts.

* Shows name, phone and email in tidy list.

## 3. Contact Search

* The user is able to search an existing contact by name.

* It has two methods;

  * Quickly looking up a dictionary (O(1))

  * Back-up linear search (O(n))

* In this way, even if people have the same name, it's possible to find them properly.

## 4. Update the Contact

* You can change the telephone number and email for a given entry.

* The search index updates automatically.

## 5. Delete the Contact

* Take one contact off the list.

* If the index needs it, rebuild.

## 6. Save & Load Contacts

* All contacts are stored in contacts.json.

* Saved contacts are reloaded when the app is launched.

* Relies on the use of JSON due to its simplicity and ease of reading.

## 7. Generate Demo Contacts

* Adds artificial contacts automatically like:

            User0, User1, User2, ...


* Applicable in testing sorting and performance.

## 8. Sorting Feature

The following two sorting algorithms are:

* **Bubble Sort** (O(n 2 )- easy and slow.

* **Merge sort** (O(n log n)) - even faster.

The actual sorting time is also measured and printed by the program in order to see the difference between the performance.