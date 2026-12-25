1 ?- grandfather(john, david).
true.

2 ?- grandmother(mary, emily).
true.

3 ?- father(john,lisa).
true.

4 ?- mother(mary,robert).
true.

5 ?- grandfather(john,lisa).
false.

6 ?- grandmother(mary,michael).
true.

7 ?- father(john,robert).
true.

8 ?- mother(mary,lisa).
true.

9 ?- mother(mary,emily).
false.

10 ?- ancestor(john,michael).
true .

11 ?- sister(lisa,robert).
true 

##Family Tree This program represents family relationships using Prolog facts and rules.

Facts (Direct Relationships): Define parent, gender (male/female), and marriage relationships.
Rules (Derived Relationships): Identify father, mother, sibling, cousin, grandfather, grandmother, uncle, aunt, spouse, and in-laws using existing facts.
Rule separator (":-"): Means "if", and comma (",") represents AND.
Variables: Capital letters such as "X", "Y", and "P" represent individuals. The program demonstrates how Prolog derives family relationships through logical reasoning.
