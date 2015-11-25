**About Math**
Add Digits//规律：任意自然数%9=各个位置上的数字最终的和
Excel Sheet Column Number // 26进制加减 ； A=1， B=2， 。。。
Excel Sheet Column Title
Majority Element //摩尔规律，count 为基准
Ugly Number //Which are positive numbers whose prime factors only include 2, 3, 5. (1 is as an ugly number.)
Happy Number // Starting with any positive integer, replace the number by the sum of the squares of its digits, and repeat      the process until the number equals 1
Power of Two // 判断一个数是否为2的次方数，而且要求时间和空间复杂度都为常数=>判断这个数的二进制找是否只有一个‘1’， 转bit操作
Plus One //10进制加法
Add Binary //2进制加法
Pascal's Triangle // f(i,j) = f(i-1,j)+f(i-1, j-1)
Pascal's Triangle II //滚动数组
Factorial Trailing Zeroes // n!后面有几个0 => n!里面有几个2*5 => n!里面有几个5或者5的倍数 => 1~n里面有几个5或者5的倍数
Palindrome Number //232
Rectangle Area //审题要清楚，
ZigZag Conversion//规律： 奇数列从上往下依次[0，row-1]； 偶数列从下往上依次[row-2 ，0）
Count Primes 
String to Integer (atoi) // 注意: 1. Integer.MAX_VALUE | Integer.MIN_VALUE; 2. 正负号； 3.非法字符

**About Tree**
Maximum Depth of Binary Tree
Minimum Depth of Binary Tree
Same Tree
Invert Binary Tree
Lowest Common Ancestor of a Binary Search Tree
Balanced Binary Tree // Math.abs(left-right)<=1， bottom to top | top to bottom
Symmetric Tree 
Binary Tree Level Order Traversal II
Binary Tree Level Order Traversal
Path Sum
Binary Tree Paths

**About LinkedList**
Delete node
Reverse Linked List
Remove Duplicates from Sorted List
https://leetcode.com/problems/remove-duplicates-from-sorted-list/
Merge Two Sorted Lists
https://leetcode.com/problems/merge-two-sorted-lists/
Intersection of Two Linked Lists
https://leetcode.com/problems/intersection-of-two-linked-lists/
Remove Nth Node From End of List
https://leetcode.com/problems/remove-nth-node-from-end-of-list/
Remove Linked List Elements
https://leetcode.com/problems/remove-linked-list-elements/
Example
Given: 1 --> 2 --> 6 --> 3 --> 4 --> 5 --> 6, val = 6
Return: 1 --> 2 --> 3 --> 4 --> 5
Palindrome Linked List
https://leetcode.com/problems/palindrome-linked-list/

**About Array**
Move Zeroes
Remove Element
Remove Duplicates from Sorted Array
Merge Sorted Array
* Count and Say // 
Summary Ranges
Rotate Array

**About HashTable **
//key is unique;
Contains Duplicate
Valid Anagram
Valid Sudoku
Contains Duplicate II
//map1.equals(map2);
boolean equals(Object o)
Compares the specified object with this map for equality. Returns true if the given object is also a map and the two maps represent the same mappings. More formally, two maps m1 and m2 represent the same mappings if m1.entrySet().equals(m2.entrySet()). This ensures that the equals method works properly across different implementations of the Map interface.
Isomorphic Strings //Given "egg", "add", return true.


**About Bit Manipulation**
Number of 1 Bits
// >>> unsigned number, 高位补0；
Reverse Bits
Reverse Integer

**About Dynamic Programming**
Climbing Stairs
House Robber

**About Data Structure/Design**
Implement Queue using Stacks
https://leetcode.com/problems/implement-queue-using-stacks/
Implement Stack using Queues
https://leetcode.com/problems/implement-stack-using-queues/
Min Stack
https://leetcode.com/problems/min-stack/

**About Stack/Queue/Dequeue/TreeSet**
Valid Parentheses(Stack)

**About String**
Length of Last Word
//String[] ss = s.trim().split(" ");
//....split("\\.")
//StringBuilder sb = new StringBuilder(s);
//sb.reverse().toString(); //sb.reverse() 之后是一个新的string
//Character.isLetter(ch)
//Character.isWhitespace(ch)
//Character.isDigit(ch)
//Character.toLowerCase(ch)
* Longest Common Prefix
// str1.indexOf(str2) <0 : str2 doesn't exist in str1
Implement strStr()
Valid Palindrome
Compare Version Numbers

**Binary Search**
First Bad Version //left 是第一个不合格的version

变态题
**Roman to Integer**
// if(小大) -> 大-小
// else(大小/大大/小小) -> 大+小 
        HashMap<Character, Integer> map = new HashMap<>();
        map.put('I',1);
        map.put('V',5);
        map.put('X',10);
        map.put('L',50);
        map.put('C',100);
        map.put('D',500);
        map.put('M',1000);