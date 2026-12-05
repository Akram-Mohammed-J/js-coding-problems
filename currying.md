# Currying in JavaScript: Concepts, Problems and Solutions

A reference guide that goes from the prerequisites to super-hard interview questions.

> **Style note:** every example uses `function () {}` instead of arrow functions. The only `=>` you will see is inside TypeScript type definitions (Problem 12), where it is type syntax and not a function.

**Contents**

1. [Prerequisites](#1-prerequisites)
2. [Core concepts](#2-core-concepts)
3. [`Symbol.toPrimitive` explained](#3-symboltoprimitive-explained)
4. [Problems 1-8 (practice set, with solutions)](#4-practice-problems-with-solutions)
5. [Extra problems 9-13 (advanced)](#5-extra-advanced-problems)
6. [Common mistakes checklist](#6-common-mistakes-checklist)
7. [Cheat sheet](#7-cheat-sheet)

---

## 1. Prerequisites

### 1.1 Functions are values

A function can be stored in a variable, passed as an argument, and returned from another function.

```js
function makeGreeter() {
  return function () {
    return "hi";
  };
}

makeGreeter()();   // "hi"
```

### 1.2 Closures

A closure is an inner function that remembers the variables of the function it was created in, even after the outer function has finished.

```js
function outer(x) {
  return function inner(y) {
    return x + y;     // inner still sees x
  };
}

const add5 = outer(5);
add5(3);    // 8
add5(10);   // 15
```

Curried functions hold earlier arguments through closures.

### 1.3 Arity

The number of parameters a function takes.

| Form | Name |
|---|---|
| `function (a) {}` | unary (arity 1) |
| `function (a, b) {}` | binary (arity 2) |
| `function (a, b, c) {}` | ternary (arity 3) |

### 1.4 Rest parameters and spread

```js
function f(...args) {      // rest: collect arguments into an array
  return args;
}
f(1, 2, 3);                // [1, 2, 3]

const merged = [...[1, 2], ...[3]];  // spread: expand an array
```

### 1.5 `apply`, `this`, and `fn.length`

- `fn.apply(thisArg, argsArray)` calls `fn` with a chosen `this` and an array of arguments.
- A regular `function` gets `this` from the call site. An arrow function takes `this` from where it was defined. Since every example here uses `function`, `this` always comes from the call site.
- `fn.length` counts only the parameters before the first default or rest parameter:

```js
(function (a, b, c) {}).length        // 3
(function (a, b = 2, c) {}).length    // 1
(function (a, ...rest) {}).length     // 1
(function (...nums) {}).length        // 0
```

---

## 2. Core concepts

### 2.1 What is currying?

Currying transforms a function that takes several arguments at once into a chain of functions that each take one argument.

```
f(a, b, c)   becomes   f(a)(b)(c)
```

```js
// Normal
function add(a, b, c) {
  return a + b + c;
}
add(1, 2, 3);  // 6

// Curried
function addC(a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
}
addC(1)(2)(3); // 6
```

Trace of `addC(1)(2)(3)`:

| Call | What happens | Returns |
|---|---|---|
| `addC(1)` | `a = 1` captured | a function waiting for `b` |
| `(2)` | `b = 2` captured | a function waiting for `c` |
| `(3)` | all known | `6` |

### 2.2 Why it is useful

You can build specialized functions from a general one, and unary functions fit `map`, `filter`, and `pipe`.

```js
function multiply(a) {
  return function (b) {
    return a * b;
  };
}

const double = multiply(2);
[1, 2, 3].map(double);   // [2, 4, 6]

function log(level) {
  return function (msg) {
    console.log("[" + level + "] " + msg);
  };
}

const info = log("INFO");
info("Server started");  // [INFO] Server started
```

### 2.3 Currying vs. partial application vs. `bind`

| | What it does | Arguments per call |
|---|---|---|
| Currying | `f(a,b,c)` becomes `f(a)(b)(c)` | One at a time (strict sense) |
| Partial application | Fixes some args now, returns a function for the rest | Any number, one extra step |
| `bind` | Built-in partial application that also sets `this` | Any number |

```js
function partial(fn, ...preset) {
  return function (...rest) {
    return fn.apply(this, [...preset, ...rest]);
  };
}

partial(add, 1)(2, 3);       // 6  (rest arrive together)
add.bind(null, 1)(2, 3);     // 6
addC(1)(2)(3);               // 6  (one per call)
```

### 2.4 Data-last argument order

Currying works best when configuration comes first and the data comes last, so that partially applied functions can be composed in a `pipe`.

### 2.5 Cost

Every call allocates closures and arrays. Avoid currying in hot loops where performance matters.

---

## 3. `Symbol.toPrimitive` explained

JS sometimes needs a primitive (number, string) but you gave it an object (functions are objects too):

```js
obj + 1       // needs a number or string
obj == 6
`${obj}`
obj * 2
```

`Symbol.toPrimitive` is a hook that lets you decide what primitive value the object turns into.

```js
const money = {
  amount: 50,
  [Symbol.toPrimitive]: function (hint) {
    return this.amount;
  }
};

money + 1;     // 51
money * 2;     // 100
`${money}`;    // "50"
```

### The `hint` argument

It is always a **string**, never a number.

| hint | Used by |
|---|---|
| `"number"` | `*`, `-`, `/`, `<`, `>`, `Number(obj)` |
| `"string"` | template literals, `String(obj)` |
| `"default"` | `+`, `==` |

Returning different values per hint:

```js
const temp = {
  c: 25,
  [Symbol.toPrimitive]: function (hint) {
    return hint === "string" ? this.c + "°C" : this.c;
  }
};

`${temp}`;    // "25°C"
temp + 5;     // 30
temp > 20;    // true
```

### Attaching it to an existing object

```js
next[Symbol.toPrimitive] = function () { return a; };   // correct
[Symbol.toPrimitive] = function () { return a; };       // WRONG: parsed as array destructuring
```

### Older equivalents

`valueOf()` handles number/default conversion and `toString()` handles string conversion. `Symbol.toPrimitive` takes priority over both.

### Remember

It only runs on **coercion**. `===` never coerces, so `sum(1)(2)(3) === 6` is always `false` when `sum(...)` returns a function.

---

## 4. Practice problems with solutions

### Problem 1 (Easy): Manual currying

Convert `add(a, b, c)` into `curriedAdd(1)(2)(3)`.

```js
curriedAdd(1)(2)(3);    // 6
curriedAdd(10)(20)(30); // 60
const addTo5 = curriedAdd(5);
addTo5(1)(1);           // 7
addTo5(2)(3);           // 10
```

**Solution**

```js
function curriedAdd(a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
}
```

**Concepts:** closures, returning functions.

---

### Problem 2 (Easy): `partial(fn, ...preset)`

```js
const add1 = partial(add, 1);
add1(2, 3);             // 6
add1(10, 20);           // 31
partial(add, 1, 2)(3);  // 6
partial(add)(1, 2, 3);  // 6
```

**Solution**

```js
function partial(fn, ...preset) {
  return function (...rest) {
    return fn.apply(this, [...preset, ...rest]);
  };
}
```

**Notes**

- The inner function must **return** the result. Logging it returns `undefined`.
- Use a regular `function` so `this` comes from the call site.
- No `const context = this` needed; pass `this` straight to `apply`.

---

### Problem 3 (Easy): Specialized functions from curried `multiply`

```js
const double = multiply(2);
const triple = multiply(3);
[1, 2, 3].map(double);                    // [2, 4, 6]
[1, 2, 3].map(triple);                    // [3, 6, 9]
[1, 2, 3, 4].filter(function (n) {
  return double(n) > 5;
});                                       // [3, 4]
```

**Solution**

```js
function multiply(a) {
  return function (b) {
    return a * b;
  };
}
```

**Why `.map(double)` works:** `map` calls `callback(element, index, array)`, but `double` declares only one parameter, so JS ignores the extra arguments.

**Gotcha with generic curry:** this extra-argument behavior bites a *generic* curry:

```js
const add = curry(function (a, b) {
  return a + b;
});

[1, 2, 3].map(add(10));  // fine: add(10) is unary
[1, 2, 3].map(add);      // add(1, 0, [1,2,3]) runs immediately -> [1, 3, 5]
```

---

### Problem 4 (Medium): Generic `curry(fn)`

```js
const sum3 = curry(function (a, b, c) {
  return a + b + c;
});
sum3(1)(2)(3);     // 6
sum3(1, 2)(3);     // 6
sum3(1)(2, 3);     // 6
sum3(1, 2, 3);     // 6

const obj = {
  base: 100,
  add: curry(function (a, b) {
    return this.base + a + b;
  })
};
obj.add(1)(2);     // 103
```

**Solution**

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function (...next) {
      return curried.apply(this, [...args, ...next]);
    };
  };
}
```

**Step by step**

1. Collect arguments with `...args`.
2. If `args.length >= fn.length`, call the original with `apply`.
3. Otherwise return a function that collects more arguments, merges them with `[...args, ...next]`, and calls `curried` again.
4. `curried` is a **named** function expression so it can call itself.

**Trace of `sum3(1, 2)(3)`**

```
sum3(1, 2)  -> args=[1,2], 2 < 3 -> returns collector
  (3)       -> args=[1,2,3], 3 >= 3 -> fn(1,2,3) -> 6
```

**Why `>=` and not `===`:** `sum3(1, 2, 3, 4)` has 4 arguments. With `===` it would never match and would wait forever. With `>=` it runs and the extra argument is ignored.

**Common bugs**

- Comparing the wrong way round (`fn.length >= args.length`) runs `fn` too early.
- Forgetting the "not enough arguments" branch returns `undefined`.

---

### Problem 5 (Medium): Infinite currying with a terminating call

```js
sum(1)(2)(3)();        // 6
sum(5)();              // 5
sum(1)(2)(3)(4)(5)();  // 15

const addTo10 = sum(10);
addTo10(5)();          // 15
addTo10(20)();         // 30
addTo10(5)(5)();       // 20
```

**Solution**

```js
function sum(a) {
  return function (b) {
    if (b === undefined) return a;  // empty call: done
    return sum(a + b);              // new closure with updated total
  };
}
```

**Notes**

- The stop signal is an **empty call** (the new argument is `undefined`), not an argument count.
- Check the *new* argument, not the accumulated array, which is never empty after the first call.
- `addTo10` is reusable because each call returns a **new** closure. Nothing shared is mutated.

---

### Problem 6 (Medium): Infinite currying without a terminating call

```js
sum(1)(2)(3) + 0;   // 6
sum(1)(2)(3) == 6;  // true
`${sum(1)(2)}`;     // "3"
sum(5) * 2;         // 10

const addTo10 = sum(10);
addTo10(5) + 0;     // 15
addTo10(20) + 0;    // 30
```

**Solution**

```js
function sum(a) {
  const next = function (b) {
    return sum(a + b);               // chaining
  };
  next[Symbol.toPrimitive] = function () {
    return a;                        // coercion
  };
  return next;
}
```

**Mental model:** each returned function has two roles.

| Role | Triggered by | Does |
|---|---|---|
| Callable | `next(2)` | returns `sum(a + 2)` |
| Coercible | `+`, `==`, `` `${}` `` | returns `a` |

**Why `sum(1)(2)(3) === 6` is never true:** `sum(...)` returns a function, `===` doesn't coerce, so it compares a function to a number.

**Common bugs**

- Writing `[Symbol.toPrimitive] = ...` without `next` in front.
- Forgetting to `return` a function from the inner function.
- Putting chaining logic inside the hook. The hook only answers "what primitive do you represent?"

---

### Problem 7 (Hard): `curryN(fn, n)`

```js
const sumAll = function (...nums) {
  return nums.reduce(function (a, b) {
    return a + b;
  }, 0);
};
sumAll.length;                 // 0, so plain curry fails

const sum4 = curryN(sumAll, 4);
sum4(1)(2)(3)(4);              // 10
sum4(1, 2)(3, 4);              // 10
sum4(1)(2, 3, 4);              // 10

const withDefault = function (a, b = 5, c) {
  return a + b + c;
};
withDefault.length;            // 1
const f = curryN(withDefault, 3);
f(1)(2)(3);                    // 6
f(1, 2)(3);                    // 6
```

**Solution**

```js
function curryN(fn, n = fn.length) {
  return function curried(...args) {
    if (args.length >= n) {
      return fn.apply(this, args);
    }
    return function (...next) {
      return curried.apply(this, [...args, ...next]);
    };
  };
}
```

**Why plain `curry` fails for `sumAll`:** `fn.length` is `0`, so `args.length >= 0` is true on the first call and the function runs immediately.

**Note:** `n = fn.length` as the default lets one function cover both cases, like Lodash's `_.curry(fn, arity)`.

---

### Problem 8 (Super hard): Curry with placeholders

```js
const _ = Symbol('placeholder');
const f = curry(function (a, b, c) {
  return a + "-" + b + "-" + c;
});

f('a', 'b', 'c');        // "a-b-c"
f('a')('b')('c');        // "a-b-c"
f(_, 'b', _)('a')('c');  // "a-b-c"
f(_, _, 'c')('a', 'b');  // "a-b-c"
f(_, 'b')('a', 'c');     // "a-b-c"
f('a', _, 'c')('b');     // "a-b-c"
```

**Rules**

1. New arguments fill placeholders from left to right.
2. Leftover new arguments are appended to the end.
3. Run only when `arity` arguments are present and none of them is a placeholder.

**Solution**

```js
const _ = Symbol('placeholder');

function curry(fn, arity = fn.length) {
  return function curried(...args) {
    const ready =
      args.length >= arity &&
      args.slice(0, arity).every(function (a) {
        return a !== _;
      });

    if (ready) return fn.apply(this, args);

    return function (...next) {
      const merged = [];
      let i = 0;
      for (const a of args) {
        if (a === _ && i < next.length) {
          merged.push(next[i++]);
        } else {
          merged.push(a);
        }
      }
      while (i < next.length) merged.push(next[i++]);
      return curried.apply(this, merged);
    };
  };
}
```

**Why `args.length >= arity` is not enough:** `f(_, 'b', _)` has 3 arguments, but two are holes, so it must not run.

**Trace of `f(_, 'b', _)('a')('c')`**

```
f(_, 'b', _)   args=[_, 'b', _]       holes -> not ready
  ('a')        merged=['a','b',_]     hole  -> not ready
    ('c')      merged=['a','b','c']   full  -> "a-b-c"
```

**Trace of `f(_, 'b')('a', 'c')`**

```
args=[_, 'b'], next=['a','c']
walk args: _ -> 'a', 'b' stays   => ['a','b']
leftover next: 'c' appended      => ['a','b','c']
```

**Gotchas**

- Keep the same `_` symbol in scope for both the caller and `curry`.
- Fill holes left to right, then append leftovers.
- Check only the first `arity` arguments for placeholders.

---

## 5. Extra advanced problems

These were in the original question list and were not worked through in the practice session.

### Problem 9: Data-last pipeline

Write curried `map`, `filter`, `reduce`, and `pipe`. Solve: "sum of squares of the even numbers."

```js
// uses the Problem 4 curry
const map = curry(function (f, xs) {
  return xs.map(f);
});

const filter = curry(function (p, xs) {
  return xs.filter(p);
});

const reduce = curry(function (f, init, xs) {
  return xs.reduce(f, init);
});

function pipe(...fns) {
  return function (x) {
    return fns.reduce(function (acc, f) {
      return f(acc);
    }, x);
  };
}

const sumSquaresOfEvens = pipe(
  filter(function (n) { return n % 2 === 0; }),    // [1,2,3,4] -> [2,4]
  map(function (n) { return n * n; }),             // -> [4,16]
  reduce(function (a, b) { return a + b; }, 0)     // -> 20
);

sumSquaresOfEvens([1, 2, 3, 4]); // 20
```

**Tests:** why argument order matters (data last) and point-free style.

---

### Problem 10: `uncurry` and `flip`

```js
function uncurry(fn) {
  return function (...args) {
    return args.reduce(function (f, a) {
      return f(a);
    }, fn);
  };
}

uncurry(function (a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
})(1, 2, 3); // 6

function flip(fn) {
  return curry(function (a, b, ...rest) {
    return fn(b, a, ...rest);
  });
}
```

`uncurry` feeds each argument into the next returned function. `flip` swaps the first two arguments.

Note: `flip` relies on `curry` and `fn.length`. Because `function (a, b, ...rest)` has `length` 2, the flipped function runs once two arguments are supplied.

---

### Problem 11: Curry with memoization

Cache results by the full argument list, so repeated calls with the same arguments don't recompute.

```js
function memoCurry(fn, arity = fn.length) {
  const cache = new Map();
  return function curried(...args) {
    if (args.length >= arity) {
      const key = JSON.stringify(args);
      if (!cache.has(key)) cache.set(key, fn.apply(this, args));
      return cache.get(key);
    }
    return function (...next) {
      return curried.apply(this, [...args, ...next]);
    };
  };
}
```

**Weaknesses of `JSON.stringify` keys:** functions are not serialized, `undefined` and `NaN` are lost or changed, and cyclic objects throw. A sturdier design uses a trie of `Map`s keyed per argument, or a `WeakMap` for object arguments.

---

### Problem 12: Typed `curry` in TypeScript (sketch)

```ts
// The => below is TypeScript type syntax, not an arrow function.
type Curried<A extends unknown[], R> =
  <T extends unknown[]>(...args: T) =>
    A extends [...T, ...infer Rest]
      ? Rest extends [] ? R : Curried<Rest, R>
      : never;

declare function curry<A extends unknown[], R>(
  fn: (...args: A) => R
): Curried<A, R>;

const f = curry(function (a: number, b: string, c: boolean) {
  return `${a}${b}${c}`;
});
const r1: string = f(1)('x')(true);
const r2: string = f(1, 'x')(true);
```

This is a sketch of the approach (variadic tuple types, conditional types, recursive aliases). It may not infer cleanly in every case, especially with literal arguments, so test it in your own project. In an interview, explaining the idea matters more than a perfect type.

---

### Problem 13: Curry that survives `this`, `new`, and async

```js
function curry(fn, arity = fn.length) {
  return function curried(...args) {
    if (args.length >= arity) {
      return new.target
        ? Reflect.construct(fn, args, new.target)
        : fn.apply(this, args);
    }
    return function (...next) {
      return curried.apply(this, [...args, ...next]);
    };
  };
}
```

- **`this`:** with regular functions and `apply`, each step uses the call-site `this`. If you used arrow functions in the chain instead, `this` would be captured from the first call. Decide which semantics you want and say so.
- **`new`:** to curry a constructor, check `new.target` and use `Reflect.construct`.
- **async:** works fine. The final call returns a Promise. `await f(1)` on a still-partial function just returns that function.

---

## 6. Common mistakes checklist

| Mistake | Fix |
|---|---|
| `console.log` inside the returned function instead of `return` | Always `return` the result |
| `fn.length >= args.length` | Should be `args.length >= fn.length` |
| No branch for "not enough arguments yet" | Return a function that collects more |
| Checking accumulated args for the "stop" signal | Check the **new** argument of the current call |
| `[Symbol.toPrimitive] = ...` | Use `next[Symbol.toPrimitive] = ...` |
| Chaining logic inside `toPrimitive` | Chain in the function body, hook returns the total |
| `typeof hint !== "number"` | `hint` is always a string |
| Function named `curry` when tests call `curryN` | Match the required names |
| Arrow function where call-site `this` is needed | Use a regular `function` |
| Trusting `fn.length` with defaults or rest | Use `curryN` with an explicit arity |
| Expecting `=== 6` to work with `toPrimitive` | `===` never coerces |

---

## 7. Cheat sheet

| Concept | One-line summary |
|---|---|
| Closure | Inner function remembers outer variables |
| Currying | `f(a,b,c)` becomes `f(a)(b)(c)` |
| Partial application | Fix some args now, supply the rest in one later call |
| Generic `curry` | Collect args until `args.length >= fn.length`, then call |
| `fn.length` limit | Ignores defaults and rest params, so use `curryN` |
| Infinite currying | Return a function every time; stop on an empty call or via `Symbol.toPrimitive` |
| `Symbol.toPrimitive` | Hook that decides what primitive an object becomes on coercion |
| Placeholders | Holes filled left to right; run only when none remain |
| Data-last | Config first, data last, so partials compose in `pipe` |
| Cost | Closures and arrays allocated on every call |

## Suggested practice order

1. Write `curriedAdd(1)(2)(3)` from memory.
2. Write `curry(fn)` from memory and trace `sum3(1, 2)(3)` on paper.
3. Write `sum(1)(2)(3)()`, then the `Symbol.toPrimitive` version.
4. Write `curryN`, then explain why it is needed.
5. Build `pipe` with curried `map`/`filter`/`reduce`.
6. Write the placeholder version without looking.
