KB1
1 ?- student(anita).
true.
2 ?- female(chitra).
true.
3 ?- playsGuitar(anita).
false.
4 ?- collegeFestival.
true.
5 ?- teacher(anita).
false.
KB2
1 ?- happy(chitra).
true.
2 ?- playsGuitar(anita).
true.
3 ?- playsGuitar(anish).
false.
4 ?- listensToMusic(chitra).
true.
KB3
1 ?- happy(bikash).
true.
2 ?- listensToMusic(bikash).
false.
3 ?- playsGuitar(chitra).
false.
4 ?- playsGuitar(bikash).
true.
KB4
1 ?- female(X).
X = anita ;
X = chitra ;
X = diya.
2 ?- admires(bikash,X).
X = anita ;
X = chitra.
3 ?- admire(anita,X).
X = rohan.
KB5
1 ?- jealous(anita,bikash).
true.
2 ?- jealous(anita,W).
W = anita ;
W = bikash.
3 ?- jealous(anita,chitra).
false.
4 ?- jealous(X,Y).
X = Y, Y = anita ;
X = anita,
Y = bikash ;
X = bikash,
Y = anita ;
X = Y, Y = bikash ;
X = Y, Y = chitra ;
X = Y, Y = deepak.

##Knowledge Base This program demonstrates basic Prolog concepts using five knowledge bases. It contains facts and rules related to college students, activities, interests, admiration, and jealousy.

Fact: Represents information and ends with a period (".").
Rule (":-"): Defines a condition that must be satisfied.
AND (","): All conditions must be true.
OR (";"): At least one condition must be true.
Variable: Starts with a capital letter (e.g., "X", "Y").
