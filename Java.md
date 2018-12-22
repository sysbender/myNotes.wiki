Java se 9 for the impatient

# 01 fundamental programming structure
1.invoke a nonstatic method on an object of the class
1. static methods are not invoked on objects. Program starts with the static main method.
1. 8 primitive types - 4 signed integer, 2 floating point types, char, boolean
1. operator and control structure are similar to those of C and JavaScript
1. Math class
1. String - unicode code points in the UTF16 encoding
1. System.out, Scanner in System.in
1. Array and Collection

```
// comment - single line, multiple line, java doc /** */
// constant
// in a class
public static final PrintStream out
// in a method
final int DAYS_PER_WEEK = 7;
// enumerated type
enum Weekday { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY};

//operator

Math class:
floorMod(position + adjustment， 12)
pow(), sqrt(), PI, E,
avoid overflow- addExact, subtractExact, incrementExact, decrementExact, negateExact
unsigned - compareUnsigned, divideUnsigned, remainderUnsigned

StrictMath class:

number type conversion : double, float, long , int
legal but may lose info : int -> float, long ->float/double

cast : int n =(int) 3.14  // discuss fractional part
Math.round()
Math.toIntExact()  // exception occurs when can not convert long to int

// relational and logical  operator
shortcut  circuit
the condition operator ? :  

bitwise operator
and & , or |,  xor ^ , flips all bit ~
bit shift : left <<, extends the sign bit into the top bits >>, fill the top bits with zero >>>

big number - can compute the result accurately
BigInteger n = BitInteger.valueof(123L); // from long
BigInteger k = new BigInteger("123"); // from string
2.0-1.1
BigDecimal.valueOf(2,0).subtract(BigDecimal.valueOf(11,1))

concatenate - 
'age is' + 3 
String.join(", ","Peter" ,"Mary"); // 1st argument is the separator string
StringBuilder class: 
.append("something"); 
.toString()

substring(begin, end+1)
String[] result = names.split(separator)

.equals // compare string
.equalsIgnoreCase("")
"first".compareTo("second") // return the difference of the first letter not match
"something"== null // test null

convert between number and string
Integer.toString(n, radix)
n +""
Integer.paserInt()
Double.ParseDouble()

string class: is immutable
startWith(), endsWith, contains
indexOf, lastIndexOf
replace(old,new)
toUpperCase, toLowerCase
trim()

CharSequence, String, StringBuilder

unicode : 
 UTF-16,
str.charAt(i), str.length() 
then 21bit unicode
int codePoint = str.codePointAt(str.offsetByCodePoints(0,i));
int length = str.codePointCount(0, str.length());

//io , java.util.Scanner
Scanner in = new Scanner(System.in);
.next() , hasNext() //read a word
.nextLine() , hasNext()
.nextInt(), hasNextInt()
.nextDouble(), hasNextDouble()

// read password
Console console =System.Console();
String username = console.readline("User name:");
char[] pass = console.readPassword("Password: ");

//redirect to file
java myclass < from.txt > to.txt

// formatted output
System.out.
println, print, 
printf("%8.2f", 1/3.0);

//control flow
switch - 
number, string, enumeration
, break; falls through to the next alternative

break ; 
break label; //labelled break;
continue;

// arrays and array lists

for each type, there is a corresponding array type.
int[], double[], 
String[] names= new String[100];
//if not assigned, array elements are filled with default value, null for object
int[] primes = {2,3,5,7};
primes = new int[] {17,19,23, 29,31};
array.length
// int mynumbers[];  c-like , is legal, not recommanded

ArrayList in java.util is a generic class. using the diamond syntax
no initializer syntax for array lists.
new ArrayList<String>(List.of("a","b","c"));
arraylist.size();
methods - add, remove, get, set

primitive class can not be used with Generic classes.
use the corresponding wrapper class instead:
Integer, Byte, Short, Long, Character, Float, Double, Boolean
ArrayList<Integer> numbers = new ArrayList<>();
numbers.add(42); // autoboxing
int first = numbers.get(0); //auto unboxing
// conversion between primitive types and wrappers is transparent, except for comparison must use .equals , not ==

//enhanced for loop
for(int n : numbers)
//clone array
int copied = Arrays.copyOf(primes, primes.length);
// clone array list
ArrayList<String> copied = new ArrayList<>(friends);
//copy array list to array
String[] names = friends.toArray(new String[0]);

//Array Algorithms
Arrays and Collections class has 
Collections.fill(), Arrays.fill(),  
Collections.sort(), Arrays.sort(),
Arrays.toString(), 
Collections.reverse()
Collections.shuffle()

// not true Multidimensional arrays
int[][] ={
{1，2，3}，
{4，5，6}，
{7，8，9}
}

Arrays.deepToString(triangle);

// variable arguments
public static double average(double... values)
// type with ... is actual an array; must be the last argument; can pass an array; use it as array in the method body



















```