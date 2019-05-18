1. Basics, Oops, Design patterns 


/* add new element to existing array javascript */

var testArr = ['abc'];

//testArr.push('abc');// It Adds the new element to the end //[ 'abc', 'abc' ]

//testArr.unshift('abc');// It Adds the new element to the begin //[ 'abc', 'abc' ]

//testArr[index] = 'abc';// It Adds the new element at some index:

//testArr.splice(index, 0, "value1", "value2", "value3");

//testArr[] = 'abc'; //SyntaxError:

//testArr = _.union(testArr, [1, 4]); // loaddash

//if (_.findWhere(testArr, 'abc') == null)  testArr.push('abc');//underscorejs



// Use Set to remove duplicate elements from the array and keep your new addition from causing a duplicate

//const numbers = [1, 1, 1, 2, 3, 100]

// existing value is not added since it exists (and array is de-duped)

testArr = Array.from(new Set([...testArr, 'abc'])); // [ 'abc' ]

//console.log(testArr);

// non-existing value is added (and array is de-duped)

testArr = Array.from(new Set([...testArr, 'def'])); // [ 'abc', 'def' ]

//console.log(testArr);console.log(testArr.includes('abc'));


var testArr2 = ['abc', 'def'];

function getKeyByValue(object, value) {

  return Object.keys(object).find(key => object[key] === value);

}

function getValueByKey(object, key) {

  return object[key];

}


//Find tot value for a given LId

var list = [{'00036072': 7}, {'00021861': 5}];

var list1 = {'00036072': 7, '00021861': 5};

var list2 = [{'LId': '00036072', 'tot': 7}, {'LId': '00021861', 'tot': 5}];

var list3 = ['00036072','00021861'];

//console.log(list.map(value => value.key));


const map = {"first" : "1", "second" : "2"};

console.log(getKeyByValue(map,"2"));

console.log(getValueByKey(map,"second"));


const LId = '00036072';

console.log(getValueByKey(list1, LId));

console.log(list3.includes('00036072'));

