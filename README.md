# -Modern-JS-Syntax-Practice

## Exercise 1: Using `map()`

The `map()` method runs a function once for every item in an array. It uses the returned values to create a **new array**.

### Walkthrough

Suppose we have an array of product prices:

```js
const prices = [5, 10, 15]
```

We want to create a new array where every price is increased by `$2`.

```js
const updatedPrices = prices.map((price) => {
  return price + 2
})

console.log(updatedPrices)
```

This prints:

```text
[7, 12, 17]
```

The original array has not changed:

```js
console.log(prices)
```

This still prints:

```text
[5, 10, 15]
```

The callback function runs three times:

```js
(price) => {
  return price + 2
}
```

Each returned value is placed into the new `updatedPrices` array.

### You Do

Use `map()` to create a new array named `excitedGreetings`.

Each greeting should have an exclamation mark added to the end.

```js
const greetings = ['Hello', 'Welcome', 'Good morning']

// Write your code here

console.log(excitedGreetings)
```

Expected result:

```text
['Hello!', 'Welcome!', 'Good morning!']
```

<details>
<summary>Solution</summary>

```js
const excitedGreetings = greetings.map((greeting) => {
  return `${greeting}!`
})

console.log(excitedGreetings)
```

</details>

---

## Exercise 2: Array Destructuring

Array destructuring lets us create variables using values from an array.

The variables receive values based on their position in the array.

### Walkthrough

```js
const favoriteFoods = ['pizza', 'tacos', 'pasta']
```

We can extract the first two values:

```js
const [firstChoice, secondChoice] = favoriteFoods

console.log(firstChoice)
console.log(secondChoice)
```

This prints:

```text
pizza
tacos
```

The first variable receives the value at index `0`.

The second variable receives the value at index `1`.

This is a shorter version of writing:

```js
const firstChoice = favoriteFoods[0]
const secondChoice = favoriteFoods[1]
```

### You Do

Use array destructuring to create variables named `goldMedal` and `silverMedal`.

```js
const finishers = ['Aisha', 'Fatima', 'Mariam']

// Write your code here

console.log(goldMedal)
console.log(silverMedal)
```

Expected result:

```text
Aisha
Fatima
```

<details>
<summary>Solution</summary>

```js
const [goldMedal, silverMedal] = finishers

console.log(goldMedal)
console.log(silverMedal)
```

</details>

---

## Exercise 3: Object Destructuring

Object destructuring lets us create variables using properties from an object.

Unlike array destructuring, object destructuring uses **property names**, not positions.

### Walkthrough

```js
const book = {
  title: 'The Hobbit',
  author: 'J.R.R. Tolkien',
  pages: 310,
}
```

We can extract the `title` and `author` properties:

```js
const { title, author } = book

console.log(title)
console.log(author)
```

This prints:

```text
The Hobbit
J.R.R. Tolkien
```

This is a shorter version of writing:

```js
const title = book.title
const author = book.author
```

The variable names must match the property names:

```js
const { title, author } = book
```

### You Do

Use object destructuring to create variables named `name` and `species`.

```js
const pet = {
  name: 'Mochi',
  species: 'cat',
  age: 3,
}

// Write your code here

console.log(name)
console.log(species)
```

Expected result:

```text
Mochi
cat
```

<details>
<summary>Solution</summary>

```js
const { name, species } = pet

console.log(name)
console.log(species)
```

</details>

---

## Exercise 4: Spread Syntax with Arrays

The spread syntax, `...`, copies the items from an existing array into a new array.

### Walkthrough

```js
const originalGuests = ['Ahmed', 'Noor']
```

We can copy the array:

```js
const copiedGuests = [...originalGuests]

console.log(copiedGuests)
```

This prints:

```text
['Ahmed', 'Noor']
```

We can also add another item while creating the new array:

```js
const updatedGuests = [...originalGuests, 'Sara']

console.log(updatedGuests)
```

This prints:

```text
['Ahmed', 'Noor', 'Sara']
```

The original array remains unchanged:

```js
console.log(originalGuests)
```

This still prints:

```text
['Ahmed', 'Noor']
```

This pattern is useful in React because we usually create a new array instead of directly changing an existing state array.

### You Do

Create a new array named `updatedColors`.

Copy all the values from `colors`, then add `'purple'` to the end.

```js
const colors = ['red', 'green', 'blue']

// Write your code here

console.log(colors)
console.log(updatedColors)
```

Expected result:

```text
['red', 'green', 'blue']
['red', 'green', 'blue', 'purple']
```

<details>
<summary>Solution</summary>

```js
const updatedColors = [...colors, 'purple']

console.log(colors)
console.log(updatedColors)
```

</details>

---

## Exercise 5: Spread Syntax with Objects

The spread syntax can also copy the properties of an object into a new object.

### Walkthrough

```js
const originalUser = {
  name: 'Layla',
  role: 'student',
}
```

We can create a copy:

```js
const copiedUser = {
  ...originalUser,
}

console.log(copiedUser)
```

This prints:

```text
{
  name: 'Layla',
  role: 'student'
}
```

We can copy the object and replace one property at the same time:

```js
const updatedUser = {
  ...originalUser,
  role: 'instructor',
}
```

Now:

```js
console.log(originalUser)
console.log(updatedUser)
```

The results are:

```text
{
  name: 'Layla',
  role: 'student'
}
```

```text
{
  name: 'Layla',
  role: 'instructor'
}
```

The order matters.

This works:

```js
const updatedUser = {
  ...originalUser,
  role: 'instructor',
}
```

The new `role` appears after the spread, so it replaces the copied value.

### You Do

Create a new object named `updatedMovie`.

Copy the properties from `movie`, but change its rating to `9`.

```js
const movie = {
  title: 'Spider-Man',
  rating: 8,
  watched: true,
}

// Write your code here

console.log(movie)
console.log(updatedMovie)
```

Expected result:

```text
{
  title: 'Spider-Man',
  rating: 8,
  watched: true
}
```

```text
{
  title: 'Spider-Man',
  rating: 9,
  watched: true
}
```

<details>
<summary>Solution</summary>

```js
const updatedMovie = {
  ...movie,
  rating: 9,
}

console.log(movie)
console.log(updatedMovie)
```

</details>

---

## Exercise 6: Computed Property Names

Normally, we write an object's property name directly:

```js
const user = {
  username: 'coder123',
}
```

Sometimes, the property name is stored inside a variable.

We can use square brackets to use that variable's value as the property name.

### Walkthrough

```js
const fieldName = 'email'
```

Now use `fieldName` as a property name:

```js
const userProfile = {
  [fieldName]: 'student@example.com',
}

console.log(userProfile)
```

This creates:

```text
{
  email: 'student@example.com'
}
```

Without the square brackets, the property would literally be named `fieldName`:

```js
const incorrectProfile = {
  fieldName: 'student@example.com',
}
```

That would create:

```text
{
  fieldName: 'student@example.com'
}
```

Computed property names are useful when the property we need to update is stored in a variable. This often happens when working with forms.

### You Do

Use the value of `settingName` as the property name inside `userSettings`.

```js
const settingName = 'theme'

// Write your code here

console.log(userSettings)
```

Expected result:

```text
{
  theme: 'dark'
}
```

<details>
<summary>Solution</summary>

```js
const userSettings = {
  [settingName]: 'dark',
}

console.log(userSettings)
```

</details>

---

## Exercise 8: Default Parameters

Default parameters give a function a fallback value.

The fallback is used when an argument is not provided.

### Walkthrough

```js
const greetUser = (name = 'Guest') => {
  console.log(`Welcome, ${name}!`)
}
```

Call the function without an argument:

```js
greetUser()
```

This prints:

```text
Welcome, Guest!
```

Call the function with an argument:

```js
greetUser('Amal')
```

This prints:

```text
Welcome, Amal!
```

Because `'Amal'` was provided, the function does not use the default value.

A function can have more than one default parameter:

```js
const describePet = (animal = 'cat', color = 'orange') => {
  console.log(`The ${animal} is ${color}.`)
}

describePet()
describePet('dog', 'brown')
```

This prints:

```text
The cat is orange.
The dog is brown.
```

### You Do

Create a function named `orderDrink`.

It should have two parameters:

* `drink` with a default value of `'water'`
* `size` with a default value of `'medium'`

The function should log a sentence such as:

```text
You ordered a medium water.
```

Test the function with and without arguments.

<details>
<summary>Solution</summary>

```js
const orderDrink = (drink = 'water', size = 'medium') => {
  console.log(`You ordered a ${size} ${drink}.`)
}

orderDrink()
orderDrink('coffee', 'large')
```

</details>

---

## Exercise 9: Ternary Expressions

A ternary is a shorter way to write a simple `if...else` statement.

A ternary has three parts:

```js
condition ? valueIfTrue : valueIfFalse
```

### Walkthrough

Here is a regular `if...else` statement:

```js
const isSignedIn = true
let message

if (isSignedIn) {
  message = 'Welcome back!'
} else {
  message = 'Please sign in.'
}
```

We can write the same decision with a ternary:

```js
const message = isSignedIn
  ? 'Welcome back!'
  : 'Please sign in.'

console.log(message)
```

Because `isSignedIn` is `true`, this prints:

```text
Welcome back!
```

Change it to `false`:

```js
const isSignedIn = false
```

Now the message will be:

```text
Please sign in.
```

Ternaries are useful in React because they can be placed inside JSX.

```jsx
<p>{isSignedIn ? 'Welcome back!' : 'Please sign in.'}</p>
```

### You Do

Use a ternary to assign a value to `accessMessage`.

If `isAdmin` is `true`, the message should be:

```text
Admin access granted.
```

Otherwise, it should be:

```text
Standard access granted.
```

```js
const isAdmin = false

// Write your code here

console.log(accessMessage)
```

<details>
<summary>Solution</summary>

```js
const accessMessage = isAdmin
  ? 'Admin access granted.'
  : 'Standard access granted.'

console.log(accessMessage)
```

</details>

---

## Exercise 10: Logical OR Defaults

The logical OR operator, `||`, can provide a fallback value.

```js
firstValue || fallbackValue
```

JavaScript uses the first value when it is truthy. Otherwise, it uses the fallback value.

### Walkthrough

```js
const savedUsername = null
const username = savedUsername || 'Guest'

console.log(username)
```

Because `savedUsername` is `null`, JavaScript uses `'Guest'`.

This prints:

```text
Guest
```

Now provide a saved username:

```js
const savedUsername = 'noor23'
const username = savedUsername || 'Guest'
```

This prints:

```text
noor23
```

The fallback is used when the first value is falsy.

Falsy values include:

```js
false
0
''
null
undefined
NaN
```

This means `||` does not only check for `null` or `undefined`.

For example:

```js
const savedScore = 0
const score = savedScore || 10

console.log(score)
```

This prints `10`, even though `0` may be a valid score.

For now, use `||` when values such as an empty string or `0` should also cause the fallback to be used.

### You Do

Create a variable named `displayName`.

Use `accountName` when it contains a truthy value. Otherwise, use `'Anonymous'`.

Test the code by changing `accountName`.

```js
const accountName = ''

// Write your code here

console.log(displayName)
```

Expected result with an empty string:

```text
Anonymous
```

<details>
<summary>Solution</summary>

```js
const displayName = accountName || 'Anonymous'

console.log(displayName)
```

</details>

---

## Exercise 11: Optional Chaining

Optional chaining, `?.`, lets us safely access a property that might not exist.

### Walkthrough

```js
const student = {
  name: 'Hamad',
}
```

The object does not have a `project` property.

This code causes an error:

```js
console.log(student.project.title)
```

JavaScript tries to access `.title` from `undefined`.

We can use optional chaining instead:

```js
console.log(student.project?.title)
```

This prints:

```text
undefined
```

It does not stop the program with an error.

Now consider an object that does have the nested property:

```js
const secondStudent = {
  name: 'Zainab',
  project: {
    title: 'Recipe Tracker',
  },
}

console.log(secondStudent.project?.title)
```

This prints:

```text
Recipe Tracker
```

Optional chaining does not create the missing property. It only prevents an error when trying to access it.

### You Do

Use optional chaining to safely access the `city` property inside `user.address`.

```js
const user = {
  name: 'Ali',
}

// Write your code here
```

The result should be `undefined` instead of an error.

Then add this property to the object and test it again:

```js
address: {
  city: 'Manama',
}
```

<details>
<summary>Solution</summary>

```js
console.log(user.address?.city)
```

After adding the address:

```js
const user = {
  name: 'Ali',
  address: {
    city: 'Manama',
  },
}

console.log(user.address?.city)
```

This prints:

```text
Manama
```

</details>
