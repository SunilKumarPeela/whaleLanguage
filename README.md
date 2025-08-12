## 🐋 Whale Language (Whale Talk)

Converts a sentence into **whale language** by:
- Keeping only vowels (`a, e, i, o, u`)
- Doubling the letters `e` and `u`
- Displaying the result in uppercase

---

### 💻 Code
```javascript
// Whale Language 

// Input text
let input = 'Turpentine and turtles';

// Vowels to keep
let vowels = ['a', 'e', 'i', 'o', 'u'];

// Array to hold whale language result
let resultArray = [];

// Loop through each letter of the input
for (let i = 0; i < input.length; i++) {
  let letter = input[i].toLowerCase();

  // Check if the letter is a vowel
  for (let j = 0; j < vowels.length; j++) {
    if (letter === vowels[j]) {
      // Push the vowel to result
      resultArray.push(letter);

      // Double 'e' and 'u'
      if (letter === 'e' || letter === 'u') {
        resultArray.push(letter);
      }
    }
  }
}

// Join and make uppercase
let whaleTalk = resultArray.join('').toUpperCase();

// Output
console.log(`Input : ${input}`);
console.log(`Whale : ${whaleTalk}`);
```

---

### 📦 Example Output
```
Input : Turpentine and turtles
Whale : UUEEIEEAUUEE
```

---

### 🎯 Skills Learned
- Nested `for` loops
- Checking elements in an array
- Array `push()` method
- Joining arrays into strings and converting to uppercase
