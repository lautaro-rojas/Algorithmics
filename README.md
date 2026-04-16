# Algorithmics

## 1. Sum Multiplier
Have a function `SumMultiplier(arr)` take the array of numbers stored in `arr` and retur the string **true** if any two number can be mul

Have the function `SumMultiplier(arr)` take the array of numbers stored in `arr` and return the string **true** if any two numbers can be multiplied so that the answer is greater than double the sum of all the elements in the array. If not, return the string **false**. 

### For example 

If `arr` is `[2, 5, 6, -6, 16, 2, 3, 6, 5, 3]` then the sum of all these elements is 42 and doubling it is 84. There are two elements in the array, $16 * 6 = 96 and 96 is greater than 84, so your program should return the string true.

### Examples

Input: `[2, 2, 2, 2, 4, 1]`

Output: `false`

Input: `[1, 1, 2, 10, 3, 1, 12]`

Output: `true`

## 2. String Reduction

Have the function `StringReduction(str)` take the `str` parameter being passed and return the smallest number you can get through the following reduction method. The method is: Only the letters a, b, and c will be given in `str` and you must take two different adjacent characters and replace it with the third.

## Examples

For example "ac" can be replaced with "b" but "aa" cannot be replaced with anything. This method is done repeatedly until the string cannot be further reduced, and the length of the resulting string is to be outputted.

For example: if `str` is "cab", then "ca" can be reduced to "b" and you get "bb" (you can also reduce it to "cc"). The reduction is done so the output should be 2. 
If `str` is "bcab", "bc" reduces to "a", so you have "aab", then "ab" reduces to "c", and the final string "ac" is reduced to "b" so the output should be 1.

Input: "abcabc"

Output: 2

Input: "cccc"

Output: 4

## 3. JSON Cleaning

Given a data structure (an object or dictionary that may contain nested objects or arrays), write a function to "clean" the data based on specific rules. The function should return the modified structure including a total count of the elements removed.

### Cleaning Rules
The program must traverse the structure deeply (recursively) and apply the following:

Remove Keys: If a key's value is "N/A", "-", or an empty string "", remove that key/pair entirely from the object.

Clean Arrays: If any of those three values ("N/A", "-", "") appear inside an array/list, remove that specific item from the array.

Removal Counter: Keep track of how many total items (both keys and array elements) were removed during the process.

Final Result: Append a new key to the root object called items_removed with the total count as its value.

### General Constraints
The program must handle nested structures (objects within objects or arrays within objects).

Do not remove keys if the value is a number (e.g., 0) or a boolean (e.g., false), unless it strictly matches the three forbidden string values.

The final output should be displayed as a formatted string (JSON-like).

## Examples 

Input

```JSON
{
  "user": {
    "name": "Daniel",
    "middle_name": "N/A",
    "last_name": "Smith",
    "details": {
      "nickname": "-",
      "hobbies": ["reading", "", "coding"]
    }
  },
  "status": "active",
  "reference": ""
}
```

Output

```JSON
{
  "user": {
    "name": "Daniel",
    "last_name": "Smith",
    "details": {
      "hobbies": ["reading", "coding"]
    }
  },
  "status": "active",
  "items_removed": 4
}
```

### Suggested Implementation Guide:

- Recursion: This problem is best solved with a recursive function that identifies the data type of each value.
- Collection Handling: Ensure your logic distinguishes between maps/dictionaries and lists/arrays before processing.
- Pointer/Reference Caution: Be careful when removing items from a list while iterating over it; it is often safer to filter into a new list or iterate backwards.


