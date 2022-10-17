What is a style guide?
======================

Before we begin, let us remind ourselves exactly what a code style guide is:

> A style guide or style manual is a set of standards for the writing and design of code. The implementation of a style guide provides uniformity in code style and formatting, often covering guidelines regarding indentation, variable and function naming conventions, where best to apply whitespace and so on.

Why is a consistent code style important?
=========================================

They say that good code is its own documentation. We don't completely agree with this (docs are important!), the fact is, the more readable our source code is, the easier it is to maintain.

Following a consistent style guide, both helps enforce this concept and improves the overall quality of the code we write. This facilitates other developers stepping in to assist with maintenance more easily and can certainly save time in the long haul.

Readable source code is arguably easier to understand as well. It's easier to browse, locate and fix bugs in and easier to optimize. It can also give us a clearer picture of how the code fits into a larger body of work.

Consistently styled code can:

*   Reduce the lead time required to understand an implementation
    
*   Make it easier to establish what code can be reused
    
*   Clarify how updates to an implementation should be styled or structured (remember that consistent code, even when written by a team, should look like one person wrote it.
    

How do we implement this for Front End projects?
================================================

Primarily this is enforced using a combination of [eslint](https://eslint.org), [stylelint](https://stylelint.io) and [prettier](https://prettier.io). Prettier is especially useful as it is set up to forcibly change your code to fit our code style guides.

Additionally, we maintain a manual list of rules that the aforementioned tools should enforce. This is available in the `@tc-react-system/eslint-config` file.

#### Note on Linter Warnings vs Errors

Linter warnings are used for rules that are not strictly required but are recommended. A warning from a linter should be carefully considered whether you should be working around it by refactoring code to use better practices or if it is really necessary add a `//eslint-disable-next-line rule-name` comment on the preceding line.

Errors should not be suppressed as they represent best practices or prevent dangerous code usage.

Proposing Changes
=================

We understand that code styles change over time, best practices become not-so-best practices, people change and other reasons. For this reason, we accept that from time to time the style guide and linter rules may be required to change. To propose changes to the style guide please follow the following steps to help keep the discussion recorded and visible to all people.

1.  Raise an issue in github.com/gazpachu/joanmira/issues and add the `code-style` label to the issue. Add your proposed changes and Pro's and Con's to each approach.
    
2.  If necessary schedule a short gathering to discuss this in person.
    
3.  Once a consensus has been reached and the issue updated to reflect as such make the relevant Wiki and/or linter changes.
    

Table of Content
================

*   1 [Note on Linter Warnings vs Errors](#CodeStylingGuidelines-NoteonLinterWarningsvsErrors)
*   2 [Writing Tests](#CodeStylingGuidelines-WritingTests)
*   3 [Coding Style](#CodeStylingGuidelines-CodingStyle)
    *   3.1 [Indentation](#CodeStylingGuidelines-Indentation)
    *   3.2 [Semicolons](#CodeStylingGuidelines-Semicolons)
    *   3.3 [Line length](#CodeStylingGuidelines-Linelength)
    *   3.4 [Quotes](#CodeStylingGuidelines-Quotes)
    *   3.5 [Whitespace](#CodeStylingGuidelines-Whitespace)
    *   3.6 [Braces](#CodeStylingGuidelines-Braces)
    *   3.7 [Naming](#CodeStylingGuidelines-Naming)
        *   3.7.1 [In General](#CodeStylingGuidelines-InGeneral)
            *   3.7.1.1 [Variable and Property names](#CodeStylingGuidelines-VariableandPropertynames)
            *   3.7.1.2 [Function and Method Names](#CodeStylingGuidelines-FunctionandMethodNames)
            *   3.7.1.3 [Class Names](#CodeStylingGuidelines-ClassNames)
            *   3.7.1.4 [Constants and Enums](#CodeStylingGuidelines-ConstantsandEnums)
        *   3.7.2 [Extra Rules](#CodeStylingGuidelines-ExtraRules)
            *   3.7.2.1 [Abbreviations and Acronyms](#CodeStylingGuidelines-AbbreviationsandAcronyms)
            *   3.7.2.2 [Private Variable](#CodeStylingGuidelines-PrivateVariable)
            *   3.7.2.3 [Specific Naming Conventions](#CodeStylingGuidelines-SpecificNamingConventions)
    *   3.8 [Variable Declarations](#CodeStylingGuidelines-VariableDeclarations)
        *   3.8.1 [Loop](#CodeStylingGuidelines-Loop)
        *   3.8.2 [Conditionals](#CodeStylingGuidelines-Conditionals)
        *   3.8.3 ["Magic Values"](#CodeStylingGuidelines-"MagicValues")
        *   3.8.4 ["Magic Numbers"](#CodeStylingGuidelines-"MagicNumbers")
        *   3.8.5 ["Magic Strings"](#CodeStylingGuidelines-"MagicStrings")
    *   3.9 [Object and Array Creation](#CodeStylingGuidelines-ObjectandArrayCreation)
        *   3.9.1 [Spread](#CodeStylingGuidelines-Spread)
    *   3.10 [Equality Operator](#CodeStylingGuidelines-EqualityOperator)
    *   3.11 [Booleans](#CodeStylingGuidelines-Booleans)
    *   3.12 [Extending Prototypes](#CodeStylingGuidelines-ExtendingPrototypes)
    *   3.13 [Control Statements](#CodeStylingGuidelines-ControlStatements)
    *   3.14 [Conditions](#CodeStylingGuidelines-Conditions)
    *   3.15 [Return Statement](#CodeStylingGuidelines-ReturnStatement)
    *   3.16 [Functions and methods](#CodeStylingGuidelines-Functionsandmethods)
    *   3.17 [Chaining/Nesting Method Calls](#CodeStylingGuidelines-Chaining/NestingMethodCalls)
    *   3.18 [Inheritance / Object oriented programming](#CodeStylingGuidelines-Inheritance/Objectorientedprogramming)
    *   3.19 [Comments](#CodeStylingGuidelines-Comments)
    *   3.20 [JSDoc](#CodeStylingGuidelines-JSDoc)
        *   3.20.1 [Comment Syntax](#CodeStylingGuidelines-CommentSyntax)
        *   3.20.2 [Class Comments](#CodeStylingGuidelines-ClassComments)
        *   3.20.3 [Method and Function Comments](#CodeStylingGuidelines-MethodandFunctionComments)
        *   3.20.4 [Property Comments](#CodeStylingGuidelines-PropertyComments)

Writing Tests
-------------

Writing new tests is composed of two parts `description` and `test/it` naming. When you write a test the name should start with `'should ...'` and each test be as concise and specific as possible. Groups of tests that are related to the same problem/method/part of the code should be grouped in a `description` tag, this description should also be as concise and specific as possible and describe what feature/function/case you are trying to check.

In the case of a test being written for a very specific case, ie a bug report, that isn't caused by a specific code problem may be created as a new `description` block. In this case, the top level description for all tests should be `issue #<issue number>: <issue topic/subject describing the problem being tested>`. Note that this should only be used if you cannot find a suitable place in the normal test description section.

Coding Style
------------

### Indentation

Yes, a highly contentious topic so let's not waste time, we use **2 spaces** for our projects. 2 spaces should be used for indentation, meaning at the beginning of lines only, not tabs.

### Semicolons

It's true that JavaScript is so awesome that you don't have to use them, but don't make this mistake and **use those semicolons**!

### Line length

Limit your lines to **120 characters**. We are not living in the 90's anymore our screen got a lot bigger, but at the same time our brains are the same, so let's not go too far, readability come first.

### Quotes

The use of **single quotes** only is highly recommended, but we won't stop you if you need to use double quotes in some specific cases.

```js
myButton.on('tap', function () {
  alert("You tapped me");
});
```

> Note: in this example single quotes are used for keys while double quotes are used for text

### Whitespace

*   Conventional operators SHOULD be surrounded by a space (including ternary operators).
    
*   Commas SHOULD be followed by a space.
    
*   Colons SHOULD be followed by a space.
    
*   Semi-colons in for statements SHOULD be followed by a space.
    
*   Semi-colons SHOULD NOT be preceded by a space.
    
*   Function calls and method calls SHOULD NOT be followed by a space. Example: `doSomething(someParameter); // NOT doSomething (someParameter)`
    
*   Logical units within a block SHOULD be separated by one blank line.
    
*   Curly braces SHOULD have inner spaces.
    

### Braces

Always start your curly braces on the same line as whatever they're opening. Also, braces should always be multiline.

```js
// Good Usage
if (time < 60) {
  console.log('less than a minute');
} else {
  console.log('a minute or more');
}

// Bad Usage
if (time < 60) { console.log('less than a minute'); } else { console.log('a minute or more'); }
```

### Naming

All names _should_ be written in American English. For a nice easy to read summary see our fork of [https://github.com/gazpachu/naming-cheatsheet](https://github.com/gazpachu/naming-cheatsheet)

#### In General

##### Variable and Property names

Should use lower camel case capitalization. They should also be descriptive. Single-character variables and uncommon abbreviations should generally be avoided. Variables should also be either const or let as according to ES6 spec, preference is const.

```js
const myName = 'John';
```

  
Also, avoid unnecessary re-assigning of variables, use const instead.

```js
// This is bad
let a;
a = b;

// This is Good
const a = b;
```

##### Function and Method Names

Should use [camel case](https://en.wikipedia.org/wiki/Camel_case) capitalization. They should also be descriptive. Single character variables and uncommon abbreviations should generally be avoided. Should be verbs or verb phrases. If you create an anonymous function you should use the arrow syntax.

```js
function getMaxLevel() {
  return 5;
}

const getMaxLevel = () => {
  return 5;
}

obj.getSomeValue();
```

##### Class Names

Should use [Pascal Case (subset of camel case)](https://en.wikipedia.org/wiki/Camel_case) and should be [Nouns](https://en.wikipedia.org/wiki/Noun).

```js
class Button {}
```

##### Constants and Enums

Should be declared as regular variables or static class properties using all capitals [snake\_case](https://en.wikipedia.org/wiki/Snake_case). “Enums” should also use `Object.freeze` to make sure they remain enums, this also helps with flow type checking.

```js
const MAX_LEVEL = 5;
const PLAYER_ATTRIBUTE = Object.freeze({
  EARTH: 1,
  WATER: 2,
  FIRE: 3
});
```

#### Extra Rules

##### Abbreviations and Acronyms

Should be avoided, and existing ones should not be uppercase when used as a name.

```js
getInnerHtml(), getXml(), XmlDocument
```

##### Private Variable

When exposed, should be prepended with a `_` (underscore) character, in almost all cases this should be avoided as javascript doesn't support private variables.

```js
this._somePrivoteVariable = statement;
```

##### Specific Naming Conventions

*   The "is" prefix **should** be used for boolean variables and methods. Alternatives include "has", "can" and "should".
    
*   The terms "initialize" or "init" **can** be used where an object or a concept is established.
    
*   UI Control variables **should** be suffixed by the control type. Examples: leftComboBox, topScrollPane.
    
*   The plural form **must** be used to name collections.
    
*   A "num" prefix or "count" postfix **should** be used for variables representing a number of objects.
    
*   Iterator variables should be called "i", "j", "k", etc. Alternatively, you can postfix a more descriptive name with "index" eg `childIndex` where this makes the code clearer.
    
*   Complement names **must** be used for complement entites. Examples; get/set, add/remove, create/destroy, start/stop, insert/delete, begin/end etc.
    
*   Negated boolean variable names **must** be avoided, eg; `isNotError` `isNotFound`.
    
*   Data coming from an API that is going to be serialized/parsed should be prefixed with `raw` (this object should not be used in the app). The parsed data should not be prefixed with `parsed`, `serialized` or any other similar prefix.
    

### Variable Declarations

Declare one variable per const/let statement and on only one line, it makes it easier to re-order the lines and put declarations in the order in which they make sense.  
Ideally, variables should be initialized where they are declared and they must be declared in the smallest scope possible. A null initialization is acceptable.

#### Loop

**Only** loop control statements may be included in the "for" loop construction.

Loop variables should be initialized immediately before the loop; loop variables in a "for" statement may be initialized in the "for" loop construction.

The use of "break" and "continue" is not discouraged.

#### Conditionals

Complex conditional expressions **should be avoided**; use temporary boolean variables instead with proper naming.

The nominal case should be put in the "if" part and the exception in the "else" part of an "if" statement.

Executable statements in conditionals **must be avoided**.

#### "Magic Values"

In general, we should avoid using any arbitrary "magic" values, two common cases are "Magic Numbers" and "Magic Strings" as outlined below.

The reasoning is that a value inserted into the code has no intrinsic value and cannot be reused without refactoring. To improve code clarity and reduce code debt we should try to reduce the amount of "Magic Values" as much as possible.

#### "Magic Numbers"

The use of magic numbers in the code should be avoided; they should be declared using named constants instead.

Acceptable usages of Magic Numbers are as follows;

*   The use of 0 and 1 as initial or incremental values in a for loop, such as for (int i = 0; i < max; i += 1)
    
*   The use of 2 to check whether a number is even or odd, as in isEven = (x % 2 == 0)
    
*   The use of simple arithmetic constants, e.g., in expressions such as circumference = 2 \* Math.PI \* radius,\[9\] or for calculating the discriminant of a quadratic equation as d = b^2 − 4\*a\*c
    
*   The use of 100 to calculate percentages
    

#### "Magic Strings"

Like "Magic Numbers", "Magic Strings" are strings used as an enum style variable in several places. As with "Magic Numbers" these should be declared using a named constant or an enum.

The only exception is when the string is used exactly once in the entire project, but even in this case, it's preferable to create a variable as it is often necessary that it will need to be reused later.

```js
// Bad
if (someValue === 'Option1' || someValue === 'Option2') ...

// Good
const OPTIONS = {
  OPTION_1: 'Option1',
  OPTION_2: 'Option2'
};
if (someValue === OPTIONS.OPTION_1 || someValue === OPTIONS.OPTION_2) ...
```

### Object and Array Creation

Use trailing commas and put short declarations on a single line. Only quote keys when your interpreter complains. Also, don't fight prettier, prettier is always right!

```js
const a = ['hello', 'world'];
const b = {
  good: 'code',
  'is generally': 'pretty'
};
const c = { short: true };
```

#### Spread

Spread are cool, they also reduce the amount of code you need to write as the compiler will handle this for you. They also are easier to read and override (though ordering is important as shown below).

```js
// Object Spread
const baseObject = { base: 1 };
const base2Object = { second: 2, ...baseObject }; // { second: 2, base: 1 }
const overrideObject = { ...baseObject, base: 2 }; // { base: 2 }
const notOverrideObject = { base: 2, ...baseObject }; // { base: 1 }
const partialOverrideObject = { base: 3, ...base2Object, second: 3 }; // { base: 1, second: 3 }

// Array Spread
const baseArray = [1, 2, 3, 4];
const extendedArray = [...baseArray, 5, 6]; // [1, 2, 3, 4, 5, 6]

// Function Param Spread
function test(...params) {
  return otherFunc(...params);
}
test(1, 'two'); // Will call otherFunc(1, 'two')
```

### Equality Operator

Programming is not about remembering [stupid rules](https://developer.mozilla.org/en-US/docs/JavaScript/Reference/Operators/Comparison_Operators). Use the triple equality operator as it will work just as expected.

```js
const a = 0;
if (a === '') {
  console.log('winning');
}
```

### Booleans

When casting a value to a boolean use `!!` not `Boolean()` as the former is more performant. Though `Boolean()` is more readable, by now everyone knows what `!!` is trying to do.

```js
// Good
const isGood = !!'string';

// Bad
const isBad = Boolean('string');
```

### Extending Prototypes

Do Not Extend the Prototypes of any native classes. Also, check your dependencies also do not do this.

### Control Statements

Control statements should always use brackets, the only exception is when you are returning early with no or a single value. For ternary expressions try not to use multiline or nested expressions as these are better expressed as if statements if they have lots of complexity, remember people have to read your code so try to only use simple ternaries. Interim variables are OK.

You will have to be wary of prettier with these rules as prettier tends to create bad uses of this that will then be picked up by eslint.

```js
// Acceptable uses of single line control statements
if (isTrue) return 3;
if (isTrue) return otherVariable;
if (isTrue) return;

// Bad uses of single line control statements
if (isTrue)
  return 3;
if (isTrue) return value1 + value2;
if (isTrue) return Object.keys(test).filter(key => !key).reduce(...);
if (isTrue) return Object.keys(test)
  .filter(key => !key)
  .reduce(...);

// Good Ternary, remember simple ternary expressions are OK, don't make them complex
const result = (isTrue) ? 1 : 2;

// Also good Ternary
const result = isTrue || isOtherCondition
  ? getTrueValue()
  : getFalseyValue();

// Only exception for Multiline Ternaries
{isTrue ? (
  <Component
    isTrue
    param={...}
  >
    <span>Something</span>
  </Component>
) : null}

// Bad Ternary (Also Bad variable declaration as the = value is on multiple lines)
// Note that this is a case that Eslint and Prettier will happily handle but is not acceptable
const result =
  isTrue ||
  (isOther1 && isOther2) ||
  (isOther3 && isOther4) ||
  (isOther5 && isSomethingElse)
    ? value
        .other()
        .map(v => v.toString())
        .join(", ")
    : value
        .notOther()
        .map(v => JSON.stringify(v))
        .join("|");
```

### Conditions

Any non-trivial conditions should be assigned to a descriptive variable.

```js
const isAuthorized = (user.isAdmin() || user.isModerator());
if (isAuthorized) {
  console.log('winning');
}
```

### Return Statement

To avoid deep nesting of if-statements, always return a function's value as early as possible.

```js
function isPercentage(val) {
  if (val < 0) return false;
  if (val > 100) return false;
  return true;
}
```

### Functions and methods

By preference, you should explicitly define the parameters passed to the function or method. Passing an object should be avoided, though this is not always practical. If you _have_ to pass an object make sure to explicitly dereference and default the values you are using.

```js
// This is bad
function move(params = {}) {
  const x = params.x || 0;
  const y = params.y || 0;
  return { x, y };
}

// This is better, but still has an extra unecessary variable.
function move(params = {}) {
  const { x = 0, y = 0 } = params;
  return { x, y };
}

// This is good
function move({ x = 0, y = 0 } = {}) {
  return { x, y };
}

// This is best
function move(x = 0, y = 0) {
  return { x, y };
}

// A case where an object is OK to pass:
// Bad version as to set just height we have to write more code;
resize(undefined, 200);

function resize(width, height) {
  if (width) {
    this.width = width;
  }
  if (height) {
    this.height = height;
  }
}

// Good version
resize({ height: 200 });

function resize({ width, height } = {}) {
  if (width) {
    this.width = width;
  }
  if (height) {
    this.height = height;
  }
}
```

### Chaining/Nesting Method Calls

Using common sense is the best way to figure out how to use method calls, make sure you format it to be easy to read. For example, if you have a mix of Chained and Nested calls use intermediate variables to clean up the code flow. If you do chain method calls make sure to indent them on new lines.

```js
// This is not clear
const transformedValue = convert(Object.keys(value).filter(value => !!value)).reduce(...);

// This is better (though a little verbose, in practice some of these lines can be merged)
const keys = Object.keys(value);
const filteredKeys = keys.filter(value => !!value);
const transformedKeys = convert(filteredKeys);
const tranformedValue = transformedKeys.reduce(...);

// In indented form
const transformedValue = Object.keys(value)
  .filter(value => !!value)
  .reduce(...);
```

### Inheritance / Object oriented programming

Object oriented programming is a fairly well-understood approach to write maintainable Software. As we use ES6 by preference you should use a class as ES6 defines it. Classes are more usable so if possible use classes over legacy objects. See the following for more guidelines.

```js
class SuperClass {
  x = 0;
  y = 0;

  move(x = 0, y = 0) {
    this.x = x;
    this.y = y;
  }
}

class Class extends SuperClass {
  // Although it is OK to define properties in the constructor, it is clearer to define them before the constructor with sensible defaults.
  height = 0;
  width = 0;

  constructor(params = {}) {
    super();
    const { width = 0, height = 0, x = 0, y = 0 } = params;
    this.width = width;
    this.height = height;
    if (x || y) {
      super.move(x, y);
    }
  }

  resize({ width, height } = {}) {
    this.width = width || this.width;
    this.height = height || this.height;
  }
}

class SubClass extends Class {
  o = {};

  constructor({ height = 0, width = 0, ...params } = {}) {
    super({
      height: width * 2 || 10,
      width,
      ...params
    });
  }

  // Override a parent method
  resize({ width, height = 0 } = {}) {
    super.resize({
      width,
      height: height + 50
    });
  }
}


// Example Usage

const myObject = new SubClass({ x: 10, width: 25 });
console.log(myObject);

myObject.resize({ width: 10, height: 10 });
console.log(myObject);
```

### Comments

Comments are the documentation of your code; **therefore tricky code should not be commented but rewritten.**

All comments should be written in English and be politically correct, even those that are supposed to be temporary.

Comments should be indented relative to their position in the code, preceding the code in question.

Even if everybody likes commented code, do not comment every single line of code; you will kill the readability of it.

Comments are supposed to explain an algorithm, not repeat it in a different language. This is wrong:

```js
// increment i by 1
i += 1;
```

Try to put comment at the top of a block of code to explain the point of it. And do not comment at the end of line of code, or only for declaration of variables (see [Code Styling Guidelines#JSDoc](#CodeStylingGuidelines-JSDoc)).

### JSDoc

If you need to learn more about JSDoc and it's tags you can visit the official [wiki](https://code.google.com/p/jsdoc-toolkit/w/list).

#### Comment Syntax

The JSDoc syntax is based on JavaDoc. Many tools extract metadata from JSDoc comments to perform code validation and optimizations. These comments must be well-formed.

```js
/**
 * A JSDoc comment should begin with a slash and 2 asterisks.
 * Inline tags should be enclosed in braces like {@code this}.
 * @desc Block tags should always start on their own line.
*/
```

#### Class Comments

Classes must be documented with a description and a type tag that identifies the constructor.

```js
/**
 * Class making something fun and easy.
 * @param {string} arg1 An argument that makes this more interesting.
 * @param {Array.<number>} arg2 List of numbers to be processed.
 * @constructor
*/
function MyClass(arg1, arg2) {
  // ...
};
```

#### Method and Function Comments

Parameter and return types should be documented. The method description may be omitted if it is obvious from the parameter or return type descriptions. Method descriptions should start with a sentence written in the third person declarative voice.

```js
/**
 * Operates on an instance of MyClass and returns something.
 * @param {MyClass} obj Instance of MyClass which leads to a long
 * comment that needs to be wrapped to two lines.
 * @return {boolean} Whether something occured.
*/
function someMethod(obj) {
  // ...
}
```

#### Property Comments

```js
/** @constructor */
function MyClass() {
  /**
   * Maximum number of things per pane.
   * @type {number}
  */
  this.paneLimit = 4;
}
```