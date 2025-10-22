# 💻 JavaScript Array Methods: `map()`, `filter()`, `reduce()`

All three — map, filter, and reduce — are higher-order functions in JavaScript used to work with arrays in an immutable way.

map() → Transforms each element in an array and returns a new array of the same length.

const nums = [1, 2, 3];
const doubled = nums.map(n => n * 2); 
// [2, 4, 6]


✅ Use it when you want to transform data.

filter() → Filters out elements based on a condition and returns a new array with only the matching elements.

const nums = [1, 2, 3, 4];
const evens = nums.filter(n => n % 2 === 0); 
// [2, 4]


✅ Use it when you want to select elements.

reduce() → Reduces all elements to a single accumulated value, using an accumulator function and an initial value.

const nums = [1, 2, 3, 4];
const sum = nums.reduce((acc, curr) => acc + curr, 0);
// 10


✅ Use it when you want to aggregate data — like sum, average, or flattening arrays.
const sum = nums.reduce((acc, curr) => acc + curr, 0);
// 10


✅ Use it when you want to aggregate data — like sum, average, or flattening arrays.
