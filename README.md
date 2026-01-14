# frontend_day_two_assignment_one
Assignment Solution for day two of Frontend Fundamentals


## Question 1 :

```
function printName() {
  if (true) {
    var name = "Akshay";
  }
  console.log(name);
}
printName();
```

Answer :

```
function printName() {
  let name;
  	if (true) {
	    name = "Akshay";
	}
  console.log(name);
}

printName();
```

Reason :
Let will be much safer to use as it is Block Scoped.

---

## Question 2 :

```
let age = "18";
if (age === 18) {
	console.log("Adult");
}else{
	console.log("Minor");
}
```

Answer :

```
let age = 18;
if (age === 18) {
	console.log("Adult");
}else{
	console.log("Minor");
}
```

Reason :
Age is number so we should not initialize it with string.

---

## Question 3 :

```
const arr = [10, 20, 30];
for (let i = 0; i <= arr.length; i++) {
	console.log(arr[i]);
}
```

Answer :

```
const arr = [10, 20, 30];
for (let i = 0; i < arr.length; i++) {
	console.log(arr[i]);
}
```

Reason :
In the initial code it will try to access out of bound element.

---

## Question 4 :

```
let data;
setTimeout(() => {
	data = "Loaded";
}, 1000);
console.log(data);
```

Answer :

```
let data;
setTimeout(() => {
	data = "Loaded";
	console.log(data);
}, 1000);
```

Reason :
Initially it will just print undefined as the setTimeout executed later by event loop. So we can put console log inside which will print when data get initilized.

---

## Question 5 :

```
function add(a, b) {
	a + b;
}
const result = add(2, 3);
console.log(result);
```

Answer :

```
function add(a, b) {
	return a + b;
}
const result = add(2, 3);
console.log(result);
```

Reason :
We have to return the result we calculated.

---

## Question 6 :

```
const user = {
	name: "John",
	age: 25,
};
function updateAge(u) {
	u.age = 30;
}
updateAge(user);
console.log(user.age);
```

Answer :

```
const user = {
	name: "John",
	age: 25,
};

function updateAge(u) {
  u.age = 30;
}

updateAge(user);
console.log(user.age);
```

Reason :
The code will work correctly updating the age.

---

## Question 7 :

```
<button id="btn">Click</button>
<script>
	const btn = document.getElementById("btn");
	btn.addEventListener("click", handleClick());
	function handleClick() {
		alert("Clicked");
	}
</script>
```

Answer :

```
<button id="btn">Click</button>
<script>
	const btn = document.getElementById("btn");
	btn.addEventListener("click", () => alert("Clicked"))
</script>
```

OR

```
<button id="btn">Click</button>
<script>
	const btn = document.getElementById("btn");
	btn.addEventListener("click", handleClick);
	function handleClick() {
		alert("Clicked");
	}
</script>
```

Reason :
Initially, we were calling the function directly. We need to pass it by reference instead, so it isn't invoked immediately.

---

## Question 8 :

```
fetch("https://api.example.com/data")
.then((res) => {
	res.json();
})
.then((data) => {
	console.log(data);
});
```

Answer :

```
fetch("https://api.example.com/data")
.then((res) => {
	return res.json();
})
.then((data) => {
	console.log(data);
});
```

Reason :
We have to return our response.

---

## Question 9 :

```
const nums = [1, 2, 3, 4];
const result = nums.map(No => {
  	if (n % 2 === 0) {
  		return n * 2;
	}
	});
console.log(result);
```

Answer :

```
const nums = [1, 2, 3, 4];
const result = nums.map(n => {
  	if (n % 2 === 0) {
  		return n * 2;
	}
	});
console.log(result);
```

Reason :
We have to pass n to apply map on it.

---

## Question 10 :

```
const person = {
	name: "Amar",
	greet: () => {
		console.log("Hello " + this.name);
	},
};
person.greet();
```

Answer :

```
const person = {
	name: "Amar",
  	greet() {
    		console.log("Hello " + this.name);
  	},
};

person.greet();
```

Reason :
We should not use arrow function as it not have it's own greet.

