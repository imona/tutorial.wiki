Language Guide for 2.0

MVEL has largely been inspired by Java syntax, but has some fundamental differences aimed at making it more efficient as an expression language, such as operators that directly support collection, array and string matching, as well as regular expressions. MVEL is used to evaluate expressions written using Java syntax.

In addition to the expression language, MVEL serves as a templating language for configuration and string construction.
Another wiki page for a summary information is: https://en.wikipedia.org/wiki/MVEL

MVEL 2.x expressions may consist of:

<ul>
	<li>Property expressions</li>
	<li>Boolean expressions</li>
	<li>Method invocations</li>
	<li>Variable assignments</li>
	<li>Function definitions</li>
</ul>

          <h2 id="BasicSyntax">Basic Syntax</h2>

MVEL is an expression language based on Java-syntax, with some marked differences specific to MVEL.&nbsp; Unlike Java however, MVEL is dynamically typed (with optional typing), meaning type qualification is not required in the source.&nbsp;

MVEL interpreters as downloadable libraries which can be integrated to the product is available. It needs to be downloaded from the [https://maven.apache.org/ maven] website. The libraries expose APIs. If an expression it passed to the interface of the library, the expression is evaluated and result is provided.


An MVEL expression can be as simple as a single identifier, or as complicated as a full blown boolean expression with method calls and inline collection creations.

<div class="section_2"><h3 id="BasicSyntax-SimplePropertyExpression">Simple Property Expression</h3>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
user.name
</pre></div></div>

In this expression, we simply have a single identifier (<strong>user.name</strong>), which by itself, is what we refer to in MVEL as a <strong>property expression</strong>, in that the only purpose of the expression is to extract a property out of a variable or context object.&nbsp; Property expressions are one of the most common uses, allowing MVEL to be used as a very high performance, easy to use, reflection-optimizer.&nbsp;
<br class="atl-forced-newline"><br>

MVEL can even be used for evaluating a boolean expression:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
user.name == 'John Doe'
</pre></div></div>

Like Java, MVEL supports the full gamut of operator precedence rules, including the ability to use bracketing to control execution order.<br class="atl-forced-newline"><br>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
(user.name == 'John Doe') &amp;&amp; ((x * 2) - 1) &gt; 20
</pre></div></div>

</div><div class="section_2"><h3 id="BasicSyntax-Multiplestatements">Multiple statements</h3>

You may write scripts with an arbitrary number of statements using the semi-colon to denote the termination of a statement.  This is required in all cases except in cases where there is only one statement, or for the last statement in a script.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
statement1; statement2; statement3
</pre></div></div>

Note the lack of semi-colon after statement3.

New lines are not substitutes for the use of the semi-colon in MVEL.

</div><div class="section_2"><h3 id="BasicSyntax-ReturnedValues">Returned Values</h3>

MVEL is designed to be an integration language at its core, allowing developers to provide simple scripting facilities for binding and logic.  As such, MVEL expressions use a ''last value out'' principle.  This means, that although MVEL supports the <code>return</code> keyword, it is almost never needed.  For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
a = 10;
b = (a = a * 2) + 10;
a;
</pre></div></div>

In this particular example, the expression returns the value of <code>a</code> as it is the last value of the expression.  It is functionally identical to:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
a = 10;
b = (a = a * 2) + 10;
return a;
</pre></div></div>

</div>
<h2 id="ValueTests">Value Tests</h2>

All equality checks in MVEL are based on ''value'' not ''reference''.  Therefore, the expression <code>foo == 'bar'</code> is the equivalent to <code>foo.equals("bar")</code> in Java.

<h3 id="ValueTests-TestingforValueEmptiness">Testing for Value Emptiness </h3>

MVEL provides a special literal for testing for emptiness of a value, cleverly named <strong>empty</strong>.

For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
foo == empty
</pre></div></div>>

The example expression will be ''true'' if the value of foo satisfies any of the requirements of emptiness.

<h3 id="ValueTests-TestingforNull">Testing for Null</h3>

MVEL allows both the use of the keyword <strong>null</strong> or <strong>nil</strong> to represent a null value.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
foo == null;
foo == nil; // same as null
</pre></div></div>

<h3 id="ValueTests-Valuecoercion">Value coercion</h3>

MVEL's type coercion system is applied in cases where two incomparable types are presented by attempting to coerce the ''right'' value to that of the type of the ''left'' value, and then vice-versa.

For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
"123" == 123;
</pre></div></div>

This expression is ''true'' in MVEL because the type coercion system will coerce the untyped number ''123'' to a String in order to perform the comparison.

                
<h2 id="InlineListMaps">Inline List, Maps and Arrays</h2>

MVEL allows you to express Lists, Maps and Arrays using simple elegant syntax.  Consider the following example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>["Bob" : new Person("Bob"), "Michael" : new Person("Michael")]</pre></div></div>

This is functionally equivalent to the following code:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
Map map = new HashMap();
map.put("Bob", new Person("Bob"));
map.put("Michael", new Person("Michael"));
</pre></div></div>

This can be a very powerful way to express data structures inside of MVEL.  You can use these constructs anywhere, even as a parameter to a method:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>something.someMethod(["foo" : "bar"]);</pre></div></div>

<h3 id="InlineList,MapsandArrays-Lists">Lists</h3>

Lists are expressed in the following format: ''[item1, item2, ...]''

For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>["Jim", "Bob", "Smith"]</pre>
</div></div>

<h3 id="InlineList,MapsandArrays-Maps">Maps</h3>

Maps are expressed in the following format: ''[key1 : value1, key2: value2, ...]''

For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>["Foo" : "Bar", "Bar" : "Foo"]</pre></div></div>

<h3 id="InlineList,MapsandArrays-Arrays">Arrays</h3>

Arrays are expressed in the following format: ''{item1, item2, ...}''

For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>{"Jim", "Bob", "Smith"}</pre></div></div>

<h3 id="InlineList,MapsandArrays-ArrayCoercion">Array Coercion</h3>

One important facet about inline arrays to understand is their special ability to be coerced to other array types.  When you declare an inline array, it is untyped, but say for example you are passing to a method that accepts int[].  You simply can write your code as the following:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>foo.someMethod({1,2,3,4});</pre></div></div>

In this case, MVEL will see that the target method accepts an <strong>int[]</strong> and automatically type the array as such.

<h3 id="InlineList,MapsandArrays-ArrayTesting">Test value presence in an Array</h3>

The <strong>contains</strong> operator tests for the presence of a value in a List, Array, Collection or Map.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>{"Jim", "Bob", "Smith"} contains something.someProperty</pre></div></div>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>!(["Jim", "Bob", "Smith"] contains something.someProperty)</pre></div></div>

<h2 id="PropertyNavigation">Property Navigation</h2>

MVEL property navigation follows well-established conventions found in other bean property expressions found in other languages such as Groovy, OGNL, EL, etc.

Unlike some other languages which require qualification depending on the underlying method of access, MVEL provides a single, unified syntax for accessing properties, static fields, maps, etc.

<h3 id="MVEL2.0PropertyNavigation-BeanProperties">Bean Properties</h3>

Most java developers are familiar with and user the getter/setter paradigm in their Java objects in order to encapsulate property accessors.&nbsp;&nbsp; For example, you might access a property from an object as such:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>user.getManager().getName();</pre></div></div>

In order to simplify this, you can access the same property using the following expression:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>user.manager.name</pre></div></div>
<blockquote>
<p>''<strong>Note:</strong> In situations where the field in the object is <strong>public</strong>, MVEL will still prefer to access the property via it's getter method.''</p></blockquote>

<h3 id="MVEL2.0PropertyNavigation-Null-SafeBeanNavigation">Null-Safe Bean Navigation</h3>

Sometimes you have property expressions which may contain a null element, requiring you to create a null-check.  You can simplify this by using the null-safe operator:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>user.?manager.name</pre></div>>

This is functionally equivalent to writing:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>if (user.manager != null) { return user.manager.name; } else { return null; }</pre></div></div>

<h3 id="MVEL2.0PropertyNavigation-Collections">Collections</h3>

Traversal of collections can also be achieved using abbreviated syntax.

<h3 id="MVEL2.0PropertyNavigation-ListAccess">List Access</h3>

Lists are accessed the same as array's.  For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre> user[5]</pre></div></div>

is the equivalent of the Java code:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>user.get(5);</pre></div></div>

<h3 id="MVEL2.0PropertyNavigation-MapAccess">Map Access</h3>

Maps are accessed in the same way as array's except any object can be passed as the index value.  For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>user["foobar"]</pre></div></div>

is the equivalent of the Java code:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>user.get("foobar");</pre></div></div>

For Maps that use a String as a key, you may use another special syntax:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>user.foobar</pre></div></div>

... Allowing you to treat the Map itself as a virtual object.

<h3 id="MVEL2.0PropertyNavigation-StringsasArrays">Strings as Arrays</h3>

For the purposes of using property indexes (as well as iteration) all Strings are treated as  arrays.  In MVEL you may refer to the first character in a String variable as such:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>foo = "My String";
foo[0]; // returns 'M';</pre></div></div>

 <h2 id="Literals">Literals</h2>

A literal is used to represent a fixed-value in the source of a particular script.

<div class="section_2"><h3 id="MVEL2.0Literals-Stringliterals">String literals</h3>

String literals may be denoted by single or double quotes.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
"This is a string literal"
'This is also string literal'
</pre></div></div>

<div class="section_3"><h3 id="MVEL2.0Literals-Stringescapesequences">String escape sequences</h3>

<ul>
	<li><code>\\</code> - Double escape allows rendering of single backslash in string.</li>
	<li><code>\n</code> - Newline</li>
	<li><code>\r</code> - Return</li>
	<li><code>\u####</code> - Unicode character (Example: <code>\uAE00</code>)</li>
	<li><code>\###</code> - Octal character (Example: <code>\73</code>)</li>
</ul>

</div></div><div class="section_2"><h3 id="MVEL2.0Literals-Numericliterals">Numeric literals</h3>

Integers can be represented in decimal (base 10), octadecimal (base 8), or hexadecimal (base 16).

A decimal integer can be expressed as any number that does not start with zero.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
125 // decimal
</pre></div></div>

An octadecimal representation of an integer is possible by prefixing the number with a zero, followed by digits ranging from 0 to 7.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
0353 // octal
</pre></div></div>

Hexidecimal is represented by prefixing the integer with <code>0x</code> followed by numbers ranging from 0-9..A-F.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
0xAFF0 // hex
</pre></div></div>

</div><div class="section_2"><h3 id="MVEL2.0Literals-Floatingpointliterals">Floating point literals</h3>

A floating point number consists of a whole number and a factional part denoted by the point/period character, with an optional type suffix.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
10.503 // a double
94.92d // a double
14.5f // a float
</pre></div></div>

</div><div class="section_2"><h3 id="MVEL2.0Literals-BigIntegerandBigDecimalliterals">BigInteger and BigDecimal literals</h3>

You can represent <code>BigInteger</code> and <code>BigDecimal</code> literals by using the suffixes <strong><code>B</code></strong> and <strong><code>I</code></strong> (uppercase is mandatory).

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
104.39484B // BigDecimal
8.4I // BigInteger
</pre></div></div>

</div><div class="section_2"><h3 id="MVEL2.0Literals-Booleanliterals">Boolean literals</h3>

Boolean literals are represented by the reserved keywords <strong><code>true</code></strong> and <strong><code>false</code></strong>.

</div><div class="section_2"><h3 id="MVEL2.0Literals-Nullliteral">Null literal</h3>

The null literal is denoted by the reserved keywords <strong><code>null</code></strong> or <strong><code>nil</code></strong>.

</div>
               
 
          <h2 id="TypeLiterals">Type Literals</h2>

Type literals are treated pretty much the same as in Java, with the following format: ''&lt;PackageName&gt;.&lt;ClassName&gt;''.

So a class may be qualified as such:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
java.util.HashMap
</pre></div></div>

Or if the class has been imported either inline by or by external configuration—it is simply referred to by its unqualified name:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
HashMap
</pre></div></div>

<div class="section_2"><h3 id="MVEL2.0TypeLiterals-NestedClasses">Nested Classes</h3>

Nested classes are not accessible through the standard dot-notation (as in Java) in MVEL 2.0.  Rather, you must qualify these classes with the <code>$</code> symbol.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
org.proctor.Person$BodyPart 
</pre></div></div>
</div>
<h2 id="ControlFlow">Flow Control</h2>

MVEL's power goes beyond simple expressions.  In fact, MVEL supports an assortment of control flow operators which will allow you to perform advanced scripting operations.

<h3 id="MVEL2.0ControlFlow-If-Then-Else">If-Then-Else</h3>

MVEL supports full, C/Java-style if-then-else blocks.   For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>if (var > 0) {
   System.out.println("Greater than zero!");
}
else if (var == -1) { 
   System.out.println("Minus one!");
}
else { 
   System.out.println("Something else!");
}</pre></div></div>

<h3 id="MVEL2.0ControlFlow-Ternarystatements">Ternary statements</h3>

Ternary statements are supported just as in Java:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>var > 0 ? "Yes" : "No";</pre></div></div>

And nested ternary statements:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>var > 0 ? "Yes" : (var == -1 ? "Minus One!" : "No")</pre></div></div>

<h3 id="MVEL2.0ControlFlow-Foreach">Foreach</h3>

One of the most powerful features in MVEL is it's <strong>foreach</strong> operator.  It is similar to the for each operator in Java 1.5 in both syntax and functionality.  It accepts two parameters separated by a colon, the first is the local variable for the current element, and the second is the collection or array to be iterated.

For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>count = 0;
foreach (name : people) {
   count++;
   System.out.println("Person #" + count + ":" + name);
}
    
System.out.println("Total people: " + count);</pre></div></div>

Since MVEL treats Strings as iterable objects you can iterate a String (character by character) with a foreach block:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>str = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";

foreach (el : str) {
   System.out.print("["+ el + "]"); 
}</pre></div></div>

The above example outputs: ''[A][B][C][D][E][F][G][H][I][J][K][L][M][N][O][P][Q][R][S][T][U][V][W][X][Y][Z]''

You can also use MVEL to count up to an integer value (from 1):

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>foreach (x : 9) { 
   System.out.print(x);
} </pre></div></div>

Which outputs: ''123456789''

<strong>Syntax Note:</strong> As of MVEL 2.0, it is now possible to simply abbreviate ''foreach'' in the same way it is in Java 5.0, by using the <strong><code>for</code></strong> keyword. For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>for (item : collection) { ... }</pre></div></div>

<h3 id="MVEL2.0ControlFlow-ForLoop">For Loop</h3>

MVEL 2.0 implements standard C for-loops:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>for (int i =0; i < 100; i++) { 
   System.out.println(i);
}</pre></div></div>

<h3 id="MVEL2.0ControlFlow-DoWhile,DoUntil">Do While, Do Until</h3>

<strong><code>do while</code></strong> and <strong><code>do until</code></strong> are implemented in MVEL, following the same convention as Java, with <strong><code>until</code></strong> being the inverse of <strong><code>while</code></strong>.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>do { 
   x = something();
} 
while (x != null);</pre></div></div>

... is semantically equivalent to ...

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">

<pre>do {
   x = something();
}
until (x == null);</pre></div></div>

<h3 id="MVEL2.0ControlFlow-While,Until">While, Until</h3>

MVEL 2.0 implements standard <strong><code>while</code></strong>, with the addition of the inverse <strong><code>until</code></strong>.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">

<pre>while (isTrue()) {
   doSomething();
}</pre></div></div>

... or ...

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">

<pre>until (isFalse()) {
   doSomething();
}</pre></div></div>

<h2 id="ProjectionsFolds">Projections and Folds</h2>

Put simply, projections are a way of representing collections.  Using a very simple syntax, you can inspect very complex object models inside collections.

Imagine you have a collection of <strong>User</strong> objects.  Each of these objects has a <strong>Parent</strong>. Now say you want to get a list of all names of the parents (assuming the Parent class has a <strong>name</strong> field) in the hierarchy of users, you would write something like this:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>parentNames = (parent.name in users);</pre></div></div>

You can even perform nested operations.  Imagine instead, that the User object had a collection member called familyMembers, and we wanted a list of all the family members names:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>familyMembers = (name in (familyMembers in users));</pre></div></div>

If you want to pass the object in the collection to a function, or use a property that clashes with another variable name, you can use <code>$</code> to refer to that object.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>typeAndPermissionList = ($.type + ", " + getPermission($) in users);</pre></div></div>

<h2 id="Assignments">Assignments</h2>

MVEL allows you assign variable in your expression, either for extraction from the runtime, or for use inside the expression.

As MVEL is a dynamically typed language, you do not have to specify a type in order to declare a new variable.  However, you may optionally do so.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
str = "My String"; // valid
String str = "My String"; // valid
</pre></div></div>

Unlike Java however, MVEL provides automatic type conversion (when possible) when assigning a value to a typed variable.  For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
String num = 1;
assert num instanceof String &amp;&amp; num == "1";
</pre></div></div>

For dynamically typed variables where you simply want to perform a type conversion, you may simply cast the value to the type you desire:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
num = (String) 1;
assert num instanceof String &amp;&amp; num == "1";
</pre></div></div>
<h2 id="FunctionDefinition">Function Definition</h2>

MVEL allows the definition of native functions with either the <strong><code>def</code></strong> or <strong><code>function</code></strong> keywords.

Functions are defined in-order of declaration, and cannot be foreword referenced.  The only exception to this is ''within'' functions themselves, it is possible to forward reference another function.

<div class="section_2"><h3 id="FunctionDefinition-ASimpleExample">A Simple Example</h3>

''Defining a Simple Function''

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
def hello() { System.out.println("Hello!"); }
</pre></div></div>

This defines a simple function called "hello" that accepts no parameters.  When called it prints "Hello!" to the console.  An MVEL-defined function works just like any regular method call, and resolution preference is to MVEL functions over base context methods.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
hello(); // calls function
</pre></div></div>

</div><div class="section_2"><h3 id="FunctionDefinition-AcceptingParametersandReturningValues">Accepting Parameters and Returning Values</h3>

Functions can be declared to accept parameters, and can return a single value.  Consider the following example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
def addTwo(a, b) { 
   a + b;
}
</pre></div></div>

This function will accept two parameters (<strong><code>a</code></strong> and <strong><code>b</code></strong>) and then adds the two variables together.  Since MVEL uses the ''last-value-out'' principle, the resultant value will be returned.  Therefore, you can use the function as follows:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
val = addTwo(5, 2);
assert val == 10;
</pre></div></div>

The <strong><code>return</code></strong> keyword can also be used to force a return a value from within the internal program flow of the function.

</div><div class="section_2"><h3 id="FunctionDefinition-Closures">Closures</h3>

MVEL allows closures.  However the functionality is not interoperable with native Java methods.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
// define a function that accepts a parameter    
def someFunction(f_ptr) { f_ptr(); }

// define a var
var a = 10;

// pass the function a closure
someFunction(def { a * 10 }); 
</pre></div></div>

</div>
                
<h2 id="LambdaExpressions">Lambda Expressions</h2>

MVEL allows the definition of lambda functions.

<div class="section_2"><h3 id="LambdaExpressions-Example">Example</h3>

''A simple lambda expression''

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
threshold = def (x) { x &gt;= 10 ? x : 0 }; result = cost + threshold(lowerBound);
</pre></div></div>

The above example defines a lambda and assigns it to the variable "threshold".  Lambda's are essentially functions that are assignable to variables.  They are essentially closures and can be used as such.

</div>
  <h2 id="Interceptors">Interceptors</h2>

MVEL provides the ability to place interceptors within a ''compiled'' expression.  This can be particularly useful for implementing change listeners or firing external events based from within an expression.

An interceptor declaration uses the ''@Syntax'', similar to annotations in Java.

You declare interceptors before a statement you wish to enclose, and as such, an interceptor may implement either before or after listeners, or both.  For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@Intercept
foreach (item : fooItems) { 
   total += fooItems.price;
}
</pre></div></div>

In this particular statement, the interceptor encloses the entire <strong>foreach</strong> block, so if the interceptor implements the after listener, that action will be fired when the foreach has completed.

<div class="section_2"><h3 id="Interceptors-Theorg.mvel.integration.InterceptorInterface">The <code>org.mvel.integration.Interceptor</code> Interface</h3>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
public interface Interceptor {
    public int doBefore(ASTNode node, VariableResolverFactory factory);
    public int doAfter(Object exitStackValue, ASTNode node, VariableResolverFactory factory);
}
</pre></div></div>

The Interceptor interface provides two methods to be implemented: <code>doBefore</code> and <code>doAfter</code>.  Here we will describe the meaning of the values passed into the methods from the MVEL runtime.

<div class="section_3"><h3 id="Interceptors-doBefore">doBefore</h3>

The <code>doBefore</code> method is called before the enclosing statement is executed.

----

<strong>org.mvel.ASTNode::node</strong>

The handle to the ASTNode is a reference to the ASTNode which is wrapped by the interceptor.  This can be used to obtain information about the actual compiled code.

    <div class="aui-message success shadowed information-macro">
                    <p class="title">About AST API

While access to the AST is provided, there is no guarantee that changes to the underlying AST API will not be changed in maintenance releases and subsequent revisions to MVEL, as certain bug fixes and performance improvements.  Also certain compiler options may effect the structure of the AST and produce unexpected results, so understand this is an advanced feature.

                   
    </div>

----

<strong>org.mvel.integration.VariableResolverFactory::factory</strong>

The variable resolver factory provides access to the current scope of variables in the expression.  Please see 3Variable Resolvers for more information.

</div><div class="section_3"><h3 id="Interceptors-doAfter">doAfter</h3>

The <code>doAfter</code> method is called after the enclosing statement has executed.

----

<strong>java.lang.Object::exitStackValue</strong>

The <code>doAfter</code> method is executed after the enclosing statement has executed, but ''not'' before the end of the frame.  Therefore, any value left on the stack at the end of the operation will still be present and therefore accessible to the interceptor.  For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
    @Intercept cost += value;
</pre></div></div>

In this particular case, the reduced value of ''cost = cost + value'' will be present on the stack until the end of the execution frame, and therefore this value will be available as the <code>exitStackValue</code> in the <code>doAfter</code> call.

----

<strong>org.mvel.ASTNode::node</strong>

This is the same AST element as is passed to <code>doBefore</code>.  See the last section for more details.

<strong>org.mvel.integration.VariableResolverFactory::factory</strong>

See the last section for more details.

</div></div><div class="section_2"><h3 id="Interceptors-UsingInterceptorsintheCompiler">Using Interceptors in the Compiler</h3>

Interceptors must be provided to the compiler prior to compiling the expression in order to wire the interceptors into the expression.  So it should be noted here that interceptors ''may not'' be used with the MVEL interpreter.

A Map is used to provide the compiler with the interceptors with the key representing the name of the interceptor, and the value being the interceptor instance.

For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>

// Create a new ParserContext
ParserContext context = new ParserContext();

Map&lt;String, Interceptor&gt; myInterceptors = new HashMap&lt;String, Interceptor&gt;();

// Create a simple interceptor.
Interceptor myInterceptor = new Interceptor() {
    public int doBefore(ASTNode node, VariableResolverFactory factory) {
        System.out.println("BEFORE!");
    }

    public int doAfter((Object value, ASTNode node, VariableResolverFactory factory) {
        System.out.println("AFTER!");
    }
};

// Now add the interceptor to the map.
myInterceptors.put("Foo", myInterceptor);

// Add the interceptors map to the parser context.
context.setInterceptors(myInterceptors);

// Compile the expression.
Serializable compiledExpression = MVEL.compileExpression(expression, context);
</pre></div></div>

    <div class="aui-message success shadowed information-macro">
                    <p class="title">Serializability of Expressions

If you intend to serialize a compiled expression for re-use across multiple runtime instances, you must ensure that your interceptors are, themselves, Serializable otherwise you will encounter serialization problems since your Interceptor ''instance'' is added to the AST directly.

                    
    </div>
</div>
           
		     <h2 id="Typing">Typing</h2>

MVEL is dynamically typed language, with static typing.  Most users of MVEL will rely simply on dynamic typing.  It's simple, and easy to work with.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
a = 10; // declare a variable 'a'
b = 15; // declare a variable 'b';

a + b;
</pre></div></div>

<div class="section_2"><h3 id="Typing-DynamicTypingandCoercion">Dynamic Typing and Coercion</h3>

The most important aspect of a language like MVEL, which interacts directly with native Java objects, which themselves are statically typed, is that of ''type coercion''.  Since MVEL cannot truly treat say, a <code>java.lang.String</code> object as a <code>java.lang.Integer</code> object for math operations, it must be able to ''coerce'' one type to another.

<strong>Performance Considerations</strong>

This is of course a serious performance consideration when using something like MVEL as an integration point at a ''hot spot'' of your application.  For heavy processing load, coercion overload is mitigated by caches and the MVEL optimizers (available only for pre-compiled expressions).  However it is not always possible to bypass the overhead of a hard coercion operation depending on what is being done.

However, if String variables are being injected into the runtime to be evaluated as Integers, it is simply not possible to prevent the runtime from needing to parse the strings into new Integer objects.  This should always be considered.

<strong>Method Calls</strong>

Calling of methods is one of the most important aspects of coercion.  Fundamentally, it allows you to directly call method without the need to finesse the inputs.  Instead the interpreter or compiler will analyze the types being passed to the method, determine what coercion needs to be done to accomplish the call, and in the case of overloaded methods, choose the method which most closely matches the input types by avoiding using coercion if possible.

<strong>Arrays</strong>

Arrays are one of the more interesting aspects of the coercion system in MVEL, in that, MVEL uses untyped arrays by default (meaning <code>Object[]</code> arrays for all intents and purposes).  Only when faced with an array type conflict, will MVEL attempt to ''coerce'' the entire array to the needed input type.  For example: in the case of a method call parameter.

Example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
myArray = {1,2,3};

// pass to method that accepts String[]
myObject.someMethod(myArray);
</pre></div></div>

In this particular case, <code>someMethod()</code> accepts a <code>String[]</code> array.  This will not fail in MVEL, instead MVEL will convert the array to a <code>String[]</code>.

</div><div class="section_2"><h3 id="Typing-StaticTyping">Static Typing</h3>

Static typing in MVEL functions just as it does in Java, but by default still works in concert with coercion.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
int num = 10;
</pre></div></div>

This declares a typed integer variable called <code>num</code>.  When you do this, the MVEL runtime <strong>will</strong> enforce the type.  For example, trying to assign an incompatible type after the declaration will result in an exception:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
num = new HashMap(); // will throw an incompatible typing exception.
</pre></div></div>

However, MVEL ''will'' perform coercion to a statically typed variable if the value being assigned is coercable.

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
num = "100"; // will work -- parses String to an integer.
</pre></div></div>

    <div class="aui-message hint shadowed information-macro">
                    <p class="title">Only once in scope

                            <span class="aui-icon icon-hint">Icon</span>
                <div class="message-content">

Once you have declared a statically typed variable, you cannot declare a new variable of the same name within the scope.  For example:

int i = 100;

int i = 200; // will throw an exception.

                    </div>
    </div>

</div><div class="section_2"><h3 id="Typing-StrictTyping">Strict Typing</h3>

Strict typing in MVEL is an optional mode for the compiler, in which all types must be fully qualified, either by declaration or inference.

<strong>Enabling Strict Mode</strong>

When compiling an expression, the compiler can be put into strict mode through the <code>ParserContext</code> by setting <code>setStrictTypeEnforcement(true)</code>.

Satisfying type strictness can be accomplished both by requiring explicit declaration of types inside the expression, or by notifying the parser ahead of time of what the types of certain inputs are.

For example:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
ExpressionCompiler compiler = new ExpressionCompiler(expr);

ParserContext context = new ParserContext();
context.setStrictTypeEnforcement(true);

context.addInput("message", Message.class);
context.addInput("person", Person.class);

compiler.compile(context);
</pre></div></div>

In this example we inform the compiler that this expression will be accepting two external inputs: <code>message</code> and <code>person</code> and what the types of those inputs are.  This allows the compiler to determine if a particular call is safe at compile time, instead of failing at runtime.

</div>
        
 <h2 id="Shell">Shell</h2>

The MVEL interactive shell allows you to directly interface with MVEL, and explore features of the MVEL language.
See also https://en.wikipedia.org/wiki/Drools
https://en.wikipedia.org/wiki/Unified_Expression_Language

<h3 id="MVELShell-LaunchingtheShell">Launching the Shell</h3>

To launch the MVEL shell, simply run the MVEL distribution JAR as an executable jar:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
</div></div>

Alternatively, you can run the shell from within your favorite IDE by setting up a run profile for the class: <strong><code>org.mvel2.sh.Main</code></strong>.

                 <h2 id="LanguageFAQ">Language FAQ</h2>  
        
    
          <div class="section_2"><h3 id="MVEL2.0LanguageFAQ-Whydoesn'tthe.classreferencework?">Why doesn't the .class reference work?</h3>

MVEL does not have a special ''.class'' identifier to refer to type literals like Java.  There are no class literals per se. Instead you refer to a class reference simply by its name. For example, if a method accepts type <code>Class</code> as a parameter you would call it just like this:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
// MVEL
someMethod(String);

// Java-equivalent
someMethod(String.class);
</pre></div></div>

In fact, MVEL treats ''.class'' as a regular bean property.  So by writing <code>String.class</code> the value returned will be an instance of <code>java.lang.Class</code> referring to <code>java.lang.Class</code> itself, since it would be the equivalent of writing <code>String.class.getClass()</code> in Java.

The principle reason for this, is that MVEL has a dynamic type system which treats types as regular variables, rather than qualified type-literals like in Java. And as such, MVEL allows for class types to be referenced as ordinary variables unlike Java, allowing for type-aliasing.

</div><div class="section_2"><h3 id="MVEL2.0LanguageFAQ-Whycan'tIwriteobject.class.name?">Why can't I write object.class.name?</h3>

This is a limitation which may be addressed in a future version of MVEL, but bean properties are ''not'' supported against <strong><code>Class</code></strong> references.  This does not mean that you cannot call methods of <strong><code>Class</code></strong>, but that you must use full qualified method calls like:

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
someVar.class.getName();     // Yes!
someVar.class.name;          // No!

someVar.getClass().getName() // Yes!
someVar.getClass().name      // No!
</pre></div></div>

This limitation is completely limited to <strong><code>java.lang.Class</code></strong> as a consequence of property-resolution orders and the way that MVEL deals with class references.

</div>

          <h1>MVEL 2.0 Templating Guide</h1>

<p>MVEL 2.0 offers a new, more powerful, and unified templating engine to bring together many of the template concepts that were introduced in 1.2. Unfortunately, the architecture of the template engine in 1.2 was inadequate for regular maintenance, and the decision to completely re-write the template engine from the ground up was made.</p>

  <h2 id="MVEL 2.0 Basic Templating">MVEL 2.0 Basic Templating</h2>

MVEL Templates are comprised of <em>orb-tags</em> inside a plaintext document.  Orb-tags denote dynamic elements of the template which the engine will evaluate at runtime.

<p>If you are familiar with FreeMarker, this type of syntax will not be completely alien to you.</p>

<p><em>For a list of all orb-tags included in MVEL 2.0 [[MVEL_Language_Guide#MVEL_2.0_Orb_Tags|click here]]</em></p>

<div class="section_2"><h3 id="MVEL2.0BasicTemplating-ASimpleTemplate">A Simple Template</h3>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>Hello, @{person.getSex() == &#39;F&#39; ? &#39;Ms.&#39; : &#39;Mr.&#39;} @{person.name}

This e-mail is to thank you for your interest in MVEL Templates 2.0.</pre>
</div></div>

<p>This template shows a simple template with a simple embedded expression.  When evaluated the output might look something like this:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
Hello, Ms. Sarah Peterson

This e-mail is to thank you for your interest in MVEL Templates 2.0.
</pre>
</div></div>

</div><div class="section_2"><h3 id="MVEL2.0BasicTemplating-Escapingthe@symbol">Escaping the @ symbol</h3>

<p>Naturally, since the @ symbol is used to denote the beginning of an orb-tag, you may need to <em>escape</em> it, to prevent it from being processed by the compiler.  Thankfully, there is only one situation where this is necessary: when you actually need to produce the string '@{' as output in your template.</p>

<p>Since the compiler requires a combination of @ and { to trigger the orb recognition, you <em>can</em> freely use @ symbols without escaping them.  For example:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
Email any questions to: foo@bar.com

@{date}
@include{&#39;disclaimer.html&#39;}
</pre>
</div></div></div>

<p>But in the case where you need an @ symbol up-against an orb-tag, you will need to escape it by repeating it twice:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@{username}@@@{domain}
</pre>
</div></div>

<p>That's two @'s to escape one symbol, and the third @ being the beginning of the tag. If this looks too messy, you can always use the alternate approach of using an expression tag, like this:</p>
<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@{username}@{&#39;@&#39;}@{domain}
</pre>
</div></div>

  <h2 id="MVEL 2.0 Orb Tags">MVEL 2.0 Orb Tags</h2>

This page contains a list of all <em>orb-tags</em> available out-of-the-box in the MVEL 2.0 templating engine.

<div class="section_2"><h3 id="MVEL2.0OrbTags-@{}ExpressionOrb"><strong>@{}</strong> <em>Expression Orb</em></h3>

<p>The expression orb is the most rudimentary form of orb-tag. It contains a value expression which will be evaluated to a string, and appended to the output template.  For example:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
Hello, my name is @{person.name}
</pre>
</div></div>

</div><div class="section_2"><h3 id="MVEL2.0OrbTags-@code{}SilentCodeTag"><strong>@code{}</strong> <em>Silent Code Tag</em></h3>

<p>The silent code tag allows you to execute MVEL expression code in your template.  It does not return a value and does not affect the formatting of the template in any way.</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@code{age = 23; name = &#39;John Doe&#39;}
@{name} is @{age} years old.
</pre>
</div></div>

<p>This template will evaluate to: <em>John Doe is 23 years old</em>.</p>

</div><div class="section_2"><h3 id="MVEL2.0OrbTags-@if{}-@else{}ControlFlowTags"><strong>@if{}-@else{}</strong> <em>Control Flow Tags</em></h3>

<p>The <strong>@if{}</strong> and <strong>@else{}</strong> tags provide full if-then-else functionality in MVEL Templates.  For example:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@if{foo != bar}
   Foo not a bar!
@else{bar != cat}
   Bar is not a cat!
@else{}
   Foo may be a Bar or a Cat!
@end{}
</pre>
</div></div>

                           
<p>All blocks in MVEL Templates <em>must</em> be terminated with an @end{} orb, except in cases of an if-then-else structure, where @else{} tags denote the termination of the previous control statement.</p>

    </div>


</div><div class="section_2"><h3 id="MVEL2.0OrbTags-@foreach{}Foreachiteration"><strong>@foreach{}</strong> <em>Foreach iteration</em></h3>

<p>The foreach tag allows you to iterate either collections or arrays in your template.  Note: that the syntax for foreach has changed in MVEL Templates 2.0 to standardize the foreach notation with that of the MVEL language itself.</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@foreach{item : products} 
 - @{item.serialNumber}
@end{}
</pre>
</div></div>

<p>MVEL 2.0 <em>requires</em> you specify an iteration variable.  While MVEL 1.2 assumed the name <em>item</em> if you did not specify an alias, this has been dropped due to some complaints about that default action.</p>

<div class="section_3"><h3 id="MVEL2.0OrbTags-Multi-iteration">Multi-iteration</h3>

<p>You can iterate more than one collection in a single foreach loop at one time by comma-separating the iterations:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@foreach{var1 : set1, var2 : set2}
  @{var1}-@{var2}
@end{}
</pre>
</div></div>

</div><div class="section_3"><h3 id="MVEL2.0OrbTags-Delimiting">Delimiting</h3>

<p>You can automatically add a text delimiter to an iteration by specifying the iterator in <strong>@end{}</strong> tag.</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@foreach{item : people}@{item.name}@end{&#39;, &#39;}
</pre>
</div></div>

<p>This would return something like: <em>John, Mary, Joseph</em>.</p>

</div></div><div class="section_2"><h3 id="MVEL2.0OrbTags-@include{}IncludeTemplateFile"><strong>@include{}</strong> <em>Include Template File</em></h3>

<p>You may include a template file into an MVEL template using this tag.</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@include{&#39;header.mv&#39;}

This is a test template.
</pre>
</div></div>

<p>You may also execute an MVEL expression inside an include tag by adding a semicolon after the template name:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@include{&#39;header.mv&#39;; title=&#39;Foo Title&#39;}
</pre>
</div></div>

</div><div class="section_2"><h3 id="MVEL2.0OrbTags-@includeNamed{}IncludeaNamedTemplate"><strong>@includeNamed{}</strong> <em>Include a Named Template</em></h3>

<p>Named templates are templates that have been precompiled and passed to the runtime via a TemplateRegistry, or templates that have been declared within the template itself.  You simply include </p>

<p>You may also execute MVEL code in an @includeNamed{} tag, just as with the @include{} tag.</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@includeNamed{&#39;fooTemplate&#39;}
@includeNamed{&#39;footerTemplate&#39;, showSomething=true}
</pre>
</div></div>

</div><div class="section_2"><h3 id="MVEL2.0OrbTags-@declare{}DeclareaTemplate"><strong>@declare{}</strong> <em>Declare a Template</em></h3>

<p>In addition to including external templates from external files, and passing them in programmatically, you can declare a template from within a template.  Which allows you to do things like this:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@declare{&#39;personTemplate&#39;}
 Name: @{name}
 Age:  @{age}
@end{}

@includeNamed{&#39;personTemplate&#39;; name=&#39;John Doe&#39;; age=22}
</pre>
</div></div>

</div><div class="section_2"><h3 id="MVEL2.0OrbTags-@comment{}Commenttag"><strong>@comment{}</strong> <em>Comment tag</em></h3>

<p>The comment tag allows you add an invisible comment to the template.  For example:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
@comment{
  This is a comment
}
Hello: @{name}!
</pre>
</div></div></div>


  <h2 id="MVEL 2.0 Template Integration">MVEL 2.0 Template Integration</h2>

          <p>Using MVEL templates is straight-forward and easy.  Like regular MVEL expressions, they can be executed interpretively, or be pre-compiled and be re-used for faster evaluation.</p>

<div class="section_2"><h3 id="MVEL2.0TemplateIntegration-Theorg.mvel.templates.TemplateRuntimeClass">The <strong><code>org.mvel.templates.TemplateRuntime</code></strong> Class</h3>

<p>The <strong><code>TemplateRuntime</code></strong> class is the center of the template engine.  You can pass a template to be evaluated to the template engine by way of the <strong><code>eval()</code></strong> method.</p>

<p>In general, the template engine follows all the same rules for context and variable binding, with an overloaded set of <strong><code>eval()</code></strong> methods.</p>

<p>Here's a simple example of parsing a template interpretively:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
String template = &quot;Hello, my name is @{name.toUpperCase()}&quot;);
Map vars = new HashMap();
vars.put(&quot;name&quot;, &quot;Michael&quot;);

String output = (String) TemplateRuntime.eval(template, vars);
</pre>
</div></div>

<p>At the end of execution, the "output" variable will contain the string: </p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
Hello, my name is MICHAEL
</pre>
</div></div>

</div><div class="section_2"><h3 id="MVEL2.0TemplateIntegration-Theorg.mvel.templates.TemplateCompilerClass">The <strong><code>org.mvel.templates.TemplateCompiler</code></strong> Class</h3>

<p>The <strong><code>TemplateCompiler</code></strong> class allows for pre-compilation of the templates.  </p>

<p>When you compile a template, a compact, reusable evaluation tree is produced that can be quickly used to evaluate a template.  It is used straightforwardly:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
String template = &quot;1 + 1 = @{1+1}&quot;;

// compile the template
CompiledTemplate compiled = TemplateCompiler.compileTemplate(template);

// execute the template
String output = (String) TemplateRuntime.execute(compiled);

</pre>
</div></div>

<p>At the end of execution, the "output" variable will contain the string:</p>

<div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre>
1 + 1 = 2
</pre>
</div></div></div>
1