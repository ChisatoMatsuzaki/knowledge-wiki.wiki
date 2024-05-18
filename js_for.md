# JavaScript の for

The date this article was written : 2021/11/22

SwiftやDartがメイン言語な私は、いつも「おや？」ってなってしまうので備忘録。

[Gistへのリンク](https://gist.github.com/ChisatoMatsuzaki/159ec760f555a96cec2ec574d434732b)

````
const dayOfWeek = [ 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'];

// for of
for (const weekName of dayOfWeek) {
  console.log(weekName);
}

// output
// Monday
// Tuesday
// Wednesday
// Thursday
// Friday
// Saturday
// Sunday


// for in
for (const index in dayOfWeek) {
  console.log(`${dayOfWeek[index]} is at position ${index}`);
}

// output
// Monday is at position 0
// Tuesday is at position 1
// Wednesday is at position 2
// Thursday is at position 3
// Friday is at position 4
// Saturday is at position 5
// Sunday is at position 6
````