# Java Core & OOP Road Map

A lesson-by-lesson path through core Java and object-oriented programming, from the first `System.out.println` to the Collections Framework. The repository holds 1,156 runnable Java files: topic walkthroughs, numbered tasks, weekly review sessions, practice questions and interview exercises.

Most examples are small, self-contained classes with their own `main` method, so you can open a file and run it straight away. Many lesson files are commented in both English and Turkish.

## Contents

- [What's inside](#whats-inside)
- [Getting started](#getting-started)
- [Learning path](#learning-path)
- [Weekly reviews](#weekly-reviews)
- [Exercises](#exercises)
- [Conventions](#conventions)
- [Contributing](#contributing)
- [Java developer roadmap](#java-developer-roadmap)
- [License](#license)
- [Author](#author)

## What's inside

| Area | Path | What you will find | Java files |
| --- | --- | --- | ---: |
| Java Core | [`src/core`](src/core) | 32 lessons (`JC01`–`JC32`) with explanations in comments and numbered tasks | 309 |
| Java OOP | [`src/oop`](src/oop) | OOP, exception handling and collections (`JOOP33`–`JOOP48`) | 156 |
| Weekly reviews | [`src/reviews`](src/reviews) | 13 recap sessions with extra examples, several drawn from software testing | 139 |
| Shorts | [`src/exercises/shorts`](src/exercises/shorts) | One compact example per topic, 51 topics | 94 |
| Questions & answers | [`src/exercises/questionsANDanswers`](src/exercises/questionsANDanswers) | Topic question sets, two tests and Replit practice questions | 286 |
| Interview exercises | [`src/exercises/interview_exercises`](src/exercises/interview_exercises) | Array, String, number and collection problems | 73 |
| Pattern programs | [`src/exercises/patternPrograms`](src/exercises/patternPrograms) | Nested-loop pattern printing | 5 |

[`src/core/reviews`](src/core/reviews) keeps an earlier copy of the first eight review weeks (92 files); [`src/reviews`](src/reviews) is the complete set.

```text
src
├── core        JC01 … JC32, lesson by lesson
├── oop         JOOP33 … JOOP48
├── reviews     review01 … review13
└── exercises
    ├── shorts
    ├── questionsANDanswers
    ├── interview_exercises
    └── patternPrograms
```

## Getting started

**Requirements:** a JDK and Git. The code base compiles cleanly on JDK 21; any recent LTS release should work. An IDE such as IntelliJ IDEA or Eclipse is recommended but not required.

```bash
git clone https://github.com/esalkan/Java-Core-Oop-Road-Map.git
cd Java-Core-Oop-Road-Map
```

**In an IDE:** open the cloned folder, select a project JDK and mark `src` as the sources root. Then open any class and run its `main` method.

**From the command line:** compile and run from the `src` directory. `javac` takes a file path; `java` takes the fully qualified class name.

```bash
cd src
javac core/JC01_ourFirstJavaCode/JC01_myFirstJavaProgram.java
java core.JC01_ourFirstJavaCode.JC01_myFirstJavaProgram
```

## Learning path

Folder prefixes give the reading order: `JC01`–`JC32` for Java Core, then `JOOP33`–`JOOP48` for OOP. Inside most folders, files are numbered the same way; files named `task_NN` are exercises that follow the explanation files.

### Java Core

| # | Topic | Folder | Files |
| ---: | --- | --- | ---: |
| 01 | Your first Java program | [`JC01_ourFirstJavaCode`](src/core/JC01_ourFirstJavaCode) | 1 |
| 02 | Printing and comments: `print` vs `println`, escape sequences | [`JC02_printingComments`](src/core/JC02_printingComments) | 8 |
| 03 | Variables and primitive data types | [`JC03_variables_dataTypes`](src/core/JC03_variables_dataTypes) | 12 |
| 04 | Arithmetic operators and type casting | [`JC04_arithmethicOperators`](src/core/JC04_arithmethicOperators) | 11 |
| 05 | Unary, assignment and relational operators | [`JC05_unaryAssignmentRelationalLogicalOperators`](src/core/JC05_unaryAssignmentRelationalLogicalOperators) | 8 |
| 06 | Logical operators | [`JC06_logicalOperators`](src/core/JC06_logicalOperators) | 5 |
| 07 | Control flow: `if`, `if-else` | [`JC07_controlFlowStatements_if_ifElse_Part_1`](src/core/JC07_controlFlowStatements_if_ifElse_Part_1) | 13 |
| 08 | Control flow: `else-if`, nested `if`, `switch-case` | [`JC08_controlFlowStatements_elseIf_switchCase_Part_2`](src/core/JC08_controlFlowStatements_elseIf_switchCase_Part_2) | 12 |
| 09 | Control flow: `switch-case` rules and practice | [`JC09_controlFlowStatements_Part_3`](src/core/JC09_controlFlowStatements_Part_3) | 7 |
| 10 | Ternary operator and the `for` loop | [`JC10_controlFlowStatements_Part_4`](src/core/JC10_controlFlowStatements_Part_4) | 9 |
| 11 | Nested `for`, `while` and `do-while` loops | [`JC11_controlFlowStatements_Part_5`](src/core/JC11_controlFlowStatements_Part_5) | 12 |
| 12 | Branching statements: `break`, `continue`, labels | [`JC12_branchingStatements`](src/core/JC12_branchingStatements) | 3 |
| 13 | Methods I: defining and calling methods, parameters | [`JC13_methods_Part_1`](src/core/JC13_methods_Part_1) | 15 |
| 14 | Methods II: return values (labs) | [`JC14_methods_Part_2`](src/core/JC14_methods_Part_2) | 12 |
| 15 | Methods III: method overloading | [`JC15_methodOverloading`](src/core/JC15_methodOverloading) | 10 |
| 16 | Classes and objects I | [`JC16_classObjects`](src/core/JC16_classObjects) | 7 |
| 17 | Classes and objects II | [`JC17_classObjects_Part_2`](src/core/JC17_classObjects_Part_2) | 4 |
| 18 | Reading user input with `Scanner` | [`JC18_readingUserInput`](src/core/JC18_readingUserInput) | 7 |
| 19 | Strings I: `length`, `charAt`, `concat`, `contains` | [`JC19_stringClass_stringManipulation_Part_01`](src/core/JC19_stringClass_stringManipulation_Part_01) | 10 |
| 20 | Strings II: `indexOf`, `replace`, `equals` | [`JC20_stringClass_stringManipulation_Part_02`](src/core/JC20_stringClass_stringManipulation_Part_02) | 8 |
| 21 | Strings III: `substring`, case conversion, `trim` | [`JC21_stringClass_stringManipulation_Part_03`](src/core/JC21_stringClass_stringManipulation_Part_03) | 4 |
| 22 | Strings IV: `startsWith`, `endsWith`, `isEmpty` and exercises | [`JC22_stringClass_stringManipulation_Part_04`](src/core/JC22_stringClass_stringManipulation_Part_04) | 12 |
| 23 | String lab and the `Random` class | [`JC23_stringClass_stringManipulation_randomClass`](src/core/JC23_stringClass_stringManipulation_randomClass) | 12 |
| 24 | Arrays I: creating and accessing arrays | [`JC24_Arrays_Part_1`](src/core/JC24_Arrays_Part_1) | 7 |
| 25 | Arrays II: `for-each`, passing and returning arrays | [`JC25_Arrays_Part_2`](src/core/JC25_Arrays_Part_2) | 10 |
| 26 | Arrays III: String arrays, `split`, introduction to 2D arrays | [`JC26_Arrays_Part_3`](src/core/JC26_Arrays_Part_3) | 8 |
| 27 | Arrays IV: 2D and ragged arrays, the `Arrays` class, Lab 4 | [`JC27_Arrays_Part_4`](src/core/JC27_Arrays_Part_4) | 19 |
| 28 | Arrays V: Lab 4 (continued) | [`JC28_Arrays_Part_5`](src/core/JC28_Arrays_Part_5) | 6 |
| 29 | Arrays VI: Lab 4 (continued) and String methods assignment | [`JC29_Arrays_Part_6`](src/core/JC29_Arrays_Part_6) | 28 |
| 30 | Wrapper classes, autoboxing, varargs, `Math` | [`JC30_wrapperClass`](src/core/JC30_wrapperClass) | 14 |
| 31 | `ArrayList` | [`JC31_ArrayList`](src/core/JC31_ArrayList) | 8 |
| 32 | `ArrayList` (continued) | [`JC32_ArrayList_Continue`](src/core/JC32_ArrayList_Continue) | 6 |

### Java OOP

| # | Topic | Folder | Files |
| ---: | --- | --- | ---: |
| 33 | Classes, objects and constructors | [`JOOP33_Class_Objects_Constructors`](src/oop/JOOP33_Class_Objects_Constructors) | 11 |
| 34 | Constructors and passing objects to methods | [`JOOP34_Constructors_PassingObjectsToMethods`](src/oop/JOOP34_Constructors_PassingObjectsToMethods) | 7 |
| – | Reference variables and garbage collection | [`JOOP3__ReferenceVariablesAndGarbageCollection`](src/oop/JOOP3__ReferenceVariablesAndGarbageCollection) | 2 |
| 35 | Encapsulation | [`JOOP35_Encapsulation`](src/oop/JOOP35_Encapsulation) | 4 |
| 36 | Static class members | [`JOOP36_StaticClassMembers`](src/oop/JOOP36_StaticClassMembers) | 17 |
| 37 | Inheritance I | [`JOOP37_Inheritance`](src/oop/JOOP37_Inheritance) | 8 |
| 38 | Inheritance II: `super`, constructor chaining | [`JOOP38_InheritanceContinue`](src/oop/JOOP38_InheritanceContinue) | 19 |
| 39 | Inheritance and access modifiers | [`JOOP39_Inheritance_AccessModifiers`](src/oop/JOOP39_Inheritance_AccessModifiers) | 4 |
| 40 | Access modifiers, the `final` keyword, method hiding | [`JOOP40_AccessModifiers_FinalKeyword_MethodHiding`](src/oop/JOOP40_AccessModifiers_FinalKeyword_MethodHiding)<br>[`JOOP40_AccessModifiers_FinalKeyword_MethodHiding_02`](src/oop/JOOP40_AccessModifiers_FinalKeyword_MethodHiding_02) | 19 |
| 41 | Abstraction | [`JOOP41_Abstraction`](src/oop/JOOP41_Abstraction) | 11 |
| 42 | Interfaces | [`JOOP42_Interface`](src/oop/JOOP42_Interface) | 13 |
| 43 | Polymorphism | [`JOOP43_Polymorphism`](src/oop/JOOP43_Polymorphism) | 14 |
| 45 | Exceptions and error handling | [`JOOP45_ExceptionsAndErrorHandling`](src/oop/JOOP45_ExceptionsAndErrorHandling) | 10 |
| 46 | Collections I: `List`, `LinkedList`, `Vector`, sorting | [`JOOP46_Collections_Part01`](src/oop/JOOP46_Collections_Part01) | 5 |
| 47 | Collections II: `Set`, `Stack`, `Queue`, `Iterator` | [`JOOP47_Collections_Part02`](src/oop/JOOP47_Collections_Part02) | 7 |
| 48 | Collections III: `Map` | [`JOOP48_Collections_Part03`](src/oop/JOOP48_Collections_Part03) | 4 |

## Weekly reviews

Each review revisits the lessons of one week with fresh examples. Use them as a checkpoint before moving on.

| Review | Focus | Files |
| --- | --- | ---: |
| [`review01`](src/reviews/review01) | Printing, primitives, first `Scanner` examples | 8 |
| [`review02`](src/reviews/review02) | Operators and `switch` | 12 |
| [`review03`](src/reviews/review03) | Loops, ternary operator, custom methods | 13 |
| [`review04`](src/reviews/review04) | Classes and objects, overloading, local vs instance variables | 20 |
| [`review05`](src/reviews/review05) | String manipulation | 9 |
| [`review06`](src/reviews/review06) | Arrays and 2D arrays | 13 |
| [`review07`](src/reviews/review07) | Char arrays, wrapper classes, `ArrayList` | 12 |
| [`review08`](src/reviews/review08) | `ArrayList`, `Collections` utility, constructors | 13 |
| [`review09`](src/reviews/review09) | Static members and inheritance | 6 |
| [`review10`](src/reviews/review10) | Inheritance case study | 6 |
| [`review11`](src/reviews/review11) | `final` keyword and abstraction examples | 12 |
| [`review12`](src/reviews/review12) | Interfaces and polymorphism | 8 |
| [`review13`](src/reviews/review13) | Exceptions and custom exceptions | 7 |

## Exercises

### Question sets

| Set | Folder | Files |
| --- | --- | ---: |
| `print()` and `println()` | [`qa01_print_and_println`](src/exercises/questionsANDanswers/qa01_print_and_println) | 8 |
| Variables | [`qa02_variables`](src/exercises/questionsANDanswers/qa02_variables) | 10 |
| Arithmetic operators | [`qa03_arithmeticOperators`](src/exercises/questionsANDanswers/qa03_arithmeticOperators) | 4 |
| Loops | [`qa04_loops`](src/exercises/questionsANDanswers/qa04_loops) | 14 |
| Nested loops | [`qa05_nestedLoops`](src/exercises/questionsANDanswers/qa05_nestedLoops) | 6 |
| Lab 01 | [`qa01_Lab`](src/exercises/questionsANDanswers/qa01_Lab) | 6 |
| Test 01 | [`qa01_test01`](src/exercises/questionsANDanswers/qa01_test01) | 29 |
| Test 02 | [`qa02_test02`](src/exercises/questionsANDanswers/qa02_test02) | 30 |

### Replit practice questions

| Category | Folder | Files |
| --- | --- | ---: |
| Basics | [`replit/basics`](src/exercises/questionsANDanswers/replit/basics) | 14 |
| Variables | [`replit/variables`](src/exercises/questionsANDanswers/replit/variables) | 10 |
| Statements | [`replit/statements`](src/exercises/questionsANDanswers/replit/statements) | 29 |
| Loops | [`replit/loops`](src/exercises/questionsANDanswers/replit/loops) | 17 |
| Methods | [`replit/methods`](src/exercises/questionsANDanswers/replit/methods) | 37 |
| Strings | [`replit/strings`](src/exercises/questionsANDanswers/replit/strings) | 25 |
| Arrays | [`replit/arrays`](src/exercises/questionsANDanswers/replit/arrays) | 14 |
| ArrayList | [`replit/arrayList`](src/exercises/questionsANDanswers/replit/arrayList) | 19 |
| OOP | [`replit/oop`](src/exercises/questionsANDanswers/replit/oop) | 13 |

### Interview exercises

| Category | Folder | Files |
| --- | --- | ---: |
| Arrays | [`array_tasks`](src/exercises/interview_exercises/array_tasks) | 22 |
| Strings | [`string_tasks`](src/exercises/interview_exercises/string_tasks) | 24 |
| Numbers | [`number_tasks`](src/exercises/interview_exercises/number_tasks) | 18 |
| Collections and maps | [`collection_map_tasks`](src/exercises/interview_exercises/collection_map_tasks) | 8 |
| Custom classes | [`other`](src/exercises/interview_exercises/other) | 1 |

### Shorts

One short, focused example per topic: useful as a quick refresher before an interview or a review session. Topics that need more than one class keep their supporting classes in a sub-folder with the same number.

<details>
<summary>All 51 topics</summary>

| # | Topic | File |
| ---: | --- | --- |
| 01 | Primitive data types | [`_01_primitiveDataTypes.java`](src/exercises/shorts/_01_primitiveDataTypes.java) |
| 02 | Primitive type casting | [`_02_primitiveTypeCasting.java`](src/exercises/shorts/_02_primitiveTypeCasting.java) |
| 03 | Ternary operator | [`_03_ternary.java`](src/exercises/shorts/_03_ternary.java) |
| 04 | `switch` statement | [`_04_switchStatement.java`](src/exercises/shorts/_04_switchStatement.java) |
| 05 | `for` loop | [`_05_forLoop.java`](src/exercises/shorts/_05_forLoop.java) |
| 06 | `while` loop | [`_06_whileLoop.java`](src/exercises/shorts/_06_whileLoop.java) |
| 07 | `do-while` loop | [`_07_doWhileLoop.java`](src/exercises/shorts/_07_doWhileLoop.java) |
| 08 | Nested loops | [`_08_nestedLoop.java`](src/exercises/shorts/_08_nestedLoop.java) |
| 09 | Branching statements | [`_09_branchingStatements.java`](src/exercises/shorts/_09_branchingStatements.java) |
| 10 | String class | [`_10_stringClass.java`](src/exercises/shorts/_10_stringClass.java) |
| 11 | String methods | [`_11_stringMethods.java`](src/exercises/shorts/_11_stringMethods.java) |
| 12 | Arrays | [`_12_arrays.java`](src/exercises/shorts/_12_arrays.java) |
| 13 | `for-each` loop | [`_13_forEachLoop.java`](src/exercises/shorts/_13_forEachLoop.java) |
| 14 | Multi-dimensional arrays | [`_14_multiDimensionalArray.java`](src/exercises/shorts/_14_multiDimensionalArray.java) |
| 15 | Custom methods: `void` | [`_15_customMethod_Void.java`](src/exercises/shorts/_15_customMethod_Void.java) |
| 16 | Custom methods: parameters | [`_16_customMethod_Parameter.java`](src/exercises/shorts/_16_customMethod_Parameter.java) |
| 17 | Custom methods: return values | [`_17_customMethod_Return.java`](src/exercises/shorts/_17_customMethod_Return.java) |
| 18 | Method overloading | [`_18_methodOverloading.java`](src/exercises/shorts/_18_methodOverloading.java) |
| 19 | Wrapper classes | [`_19_wrapperClasses.java`](src/exercises/shorts/_19_wrapperClasses.java) |
| 20 | `ArrayList` | [`_20_arrayList.java`](src/exercises/shorts/_20_arrayList.java) |
| 21 | `Collections` utility | [`_21_collectionsUtility.java`](src/exercises/shorts/_21_collectionsUtility.java) |
| 22 | Classes and objects | [`_22_classObjects.java`](src/exercises/shorts/_22_classObjects.java) |
| 23 | Constructors and `this` | [`_23_constructorsThisKeyword.java`](src/exercises/shorts/_23_constructorsThisKeyword.java) |
| 24 | Static members | [`_24_statics.java`](src/exercises/shorts/_24_statics.java) |
| 25 | Static blocks | [`_25_staticBlock.java`](src/exercises/shorts/_25_staticBlock.java) |
| 26 | Access modifiers | [`_26_accessModifiers.java`](src/exercises/shorts/_26_accessModifiers.java) |
| 27 | Encapsulation | [`_27_OOP_Encapsulation.java`](src/exercises/shorts/_27_OOP_Encapsulation.java) |
| 28 | Inheritance | [`_28_OOP_Inheritence.java`](src/exercises/shorts/_28_OOP_Inheritence.java) |
| 29 | `super` keyword | [`_29_superKeyword.java`](src/exercises/shorts/_29_superKeyword.java) |
| 30 | Single inheritance | [`_30_singleInheritence.java`](src/exercises/shorts/_30_singleInheritence.java) |
| 31 | Hierarchical inheritance | [`_31_hierarchicalInheritance.java`](src/exercises/shorts/_31_hierarchicalInheritance.java) |
| 32 | Multilevel inheritance | [`_32_multiLevelInheritance.java`](src/exercises/shorts/_32_multiLevelInheritance.java) |
| 33 | Method overriding | [`_33_methodOverriding.java`](src/exercises/shorts/_33_methodOverriding.java) |
| 34 | Exceptions vs errors | [`_34_exceptions_errors.java`](src/exercises/shorts/_34_exceptions_errors.java) |
| 35 | Exception handling: `try-catch` | [`_35_exceptionHandlingTryCatch.java`](src/exercises/shorts/_35_exceptionHandlingTryCatch.java) |
| 36 | `throws` keyword | [`_36_throwsKeyword.java`](src/exercises/shorts/_36_throwsKeyword.java) |
| 37 | `throw` keyword | [`_37_throwKeyword.java`](src/exercises/shorts/_37_throwKeyword.java) |
| 38 | Abstraction | [`_38_OOP_Abstraction.java`](src/exercises/shorts/_38_OOP_Abstraction.java) |
| 39 | Abstract vs concrete classes | [`_39_abstract_vs_concrete_class.java`](src/exercises/shorts/_39_abstract_vs_concrete_class.java) |
| 40 | Abstraction with interfaces | [`_40_OOP_Abstraction_INTERFACE.java`](src/exercises/shorts/_40_OOP_Abstraction_INTERFACE.java) |
| 41 | Abstract class vs interface | [`_41_abstractClass_vs_Interface.java`](src/exercises/shorts/_41_abstractClass_vs_Interface.java) |
| 42 | Polymorphism | [`_42_OOP_Polymorphism.java`](src/exercises/shorts/_42_OOP_Polymorphism.java) |
| 43 | `instanceof` keyword | [`_43_instanceof_keyword.java`](src/exercises/shorts/_43_instanceof_keyword.java) |
| 44 | Reference type casting | [`_44_referenceTypeCasting.java`](src/exercises/shorts/_44_referenceTypeCasting.java) |
| 45 | `String` vs `StringBuilder` vs `StringBuffer` | [`_45_String_vs_StringBuilder_vs_StringBuffer.java`](src/exercises/shorts/_45_String_vs_StringBuilder_vs_StringBuffer.java) |
| 46 | Collections overview | [`_46_collections.java`](src/exercises/shorts/_46_collections.java) |
| 47 | `List` interface | [`_47_listInterface.java`](src/exercises/shorts/_47_listInterface.java) |
| 48 | `Set` interface | [`_48_setInterface.java`](src/exercises/shorts/_48_setInterface.java) |
| 49 | `Queue` interface | [`_49_queueInterface.java`](src/exercises/shorts/_49_queueInterface.java) |
| 50 | `Iterable` interface | [`_50_iterable_Interface.java`](src/exercises/shorts/_50_iterable_Interface.java) |
| 51 | `Map` interface | [`_51_map_interface.java`](src/exercises/shorts/_51_map_interface.java) |

</details>

### Pattern programs

[`src/exercises/patternPrograms`](src/exercises/patternPrograms) contains five nested-loop pattern exercises (`Pattern01`–`Pattern05`).

## Conventions

- **Packages mirror folders.** A file in `src/core/JC03_variables_dataTypes` declares `package core.JC03_variables_dataTypes;`, so `src` must be the sources root.
- **One runnable class per example.** Most files have their own `main` method. Examples that model objects pair a class with a `...Test` or `...Main` class that runs it.
- **Numbered files.** Within a lesson folder, lower numbers come first; `task_NN` files are the exercises for that lesson.
- **Exercise status.** Practice questions state the task in a comment at the top of `main`, usually followed by a status note such as `Solved and Test Cases Passed`. A few are marked as not yet solved or not passing.
- **Bilingual comments.** Many explanations are written in English and followed by a Turkish translation.

## Contributing

Corrections, additional exercises and alternative solutions are welcome.

1. Fork the repository and create a branch for your change.
2. Follow the existing structure: put the file in the matching lesson or exercise folder, keep the package declaration in line with the folder path and continue the numbering.
3. Make sure the file compiles and runs on its own.
4. Open a pull request with a short description of what you added or fixed.

Found a mistake but have no time for a fix? Opening an issue is just as helpful.

## Java developer roadmap

This repository covers the Java language core and the Collections branch of the roadmap below. Build tools, frameworks, testing libraries and databases are the next steps after it.

![Java Developer Roadmap, 2021 edition](2021%20Java%20Developer%20RoadMap.png)

## License

Released under the [MIT License](LICENSE). You are free to use, copy, modify and share everything in this repository, including for commercial purposes, as long as the copyright notice and the license text stay with the copies.

If you reuse the notes or exercises in a course, article or another repository, please credit the source with a link back to this repository.

## Author

Maintained by [esalkan](https://github.com/esalkan).
