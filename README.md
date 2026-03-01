# Java Streams Practice Questions Part-1 : [Link](https://www.w3resource.com/java-exercises/stream/index.php)

## 1: Calculate average of integers using streams

Site Code:
```
import java.util.Arrays;
import java.util.List;

public class Main {
  public static void main(String[] args) {
    List < Integer > nums = Arrays.asList(1, 3, 6, 8, 10, 18, 36);
    System.out.println("List of numbers: " + nums);

    // Calculate the average using streams
    double average = nums.stream()
      .mapToDouble(Integer::doubleValue)
      .average()
      .orElse(0.0);

    System.out.println("Average value of the said numbers: " + average);
  }
}
```

## 2: Convert strings to upper/lowercase using streams
Site Code:
```
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
  public static void main(String[] args) {
    List < String > colors = Arrays.asList("RED", "grEEn", "white", "Orange", "pink");
    System.out.println("List of strings: " + colors);
    // Convert strings to uppercase using streams
    List < String > uppercaseStrings = colors.stream()
      .map(String::toUpperCase)
      .collect(Collectors.toList());

    System.out.println("\nUppercase Strings: " + uppercaseStrings);

    // Convert strings to lowercase using streams
    List < String > lowercaseStrings = colors.stream()
      .map(String::toLowerCase)
      .collect(Collectors.toList());

    System.out.println("Lowercase Strings: " + lowercaseStrings);
  }
}
```

## 3: Sum even and odd numbers in list using streams
My Code:
```
import java.util.*;
import java.io.*;
public class Main
{
	public static void main(String[] args) {
			List<Integer>list=Arrays.asList(1,2,3,4);

            /*Way 1*/
            int oddsum=list.stream().filter(n->n%2!=0).mapToInt(Integer::intValue).sum();
            int evensum=list.stream().filter(n->n%2==0).mapToInt(Integer::intValue).sum();
            
            /*Way 2*/
            int[]arr=new int[2];
        list.stream().forEach(n->{
            if(n%2==0)arr[1]+=n;
            else arr[0]+=n;
        });
          
        System.out.println("Odd Sum way 1: "+oddsum);
	    System.out.println("Even Sum way1 1: "+evensum);
        System.out.println("Odd Sum way 2: "+arr[0]);
	    System.out.println("Even Sum way1 2: "+arr[1]);
	}
}
```

Site Code:
```
import java.util.Arrays;
import java.util.List;

public class NumberSum {
  public static void main(String[] args) {
    List < Integer > numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

    // Sum of even numbers
    int sumOfEvens = numbers.stream()
      .filter(num -> num % 2 == 0)
      .mapToInt(Integer::intValue)
      .sum();

    System.out.println("Sum of even numbers: " + sumOfEvens);

    // Sum of odd numbers
    int sumOfOdds = numbers.stream()
      .filter(num -> num % 2 != 0)
      .mapToInt(Integer::intValue)
      .sum();

    System.out.println("Sum of odd numbers: " + sumOfOdds);
  }
}
```

## 4: Remove duplicates from list using streams
Site Code:
```
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
  public static void main(String[] args) {
    List < Integer > nums = Arrays.asList(10, 23, 22, 23, 24, 24, 33, 15, 26, 15);
    System.out.println("Original List of numbers: " + nums);
    // Remove duplicates
    List < Integer > distinctNumbers = nums.stream()
      .distinct()
      .collect(Collectors.toList());
    System.out.println("After removing duplicates from the said list: " + distinctNumbers);
  }
}
```

## 5: Count strings starting with letter using streams
```
import java.util.Arrays;
import java.util.List;

public class Main {
  public static void main(String[] args) {
    List < String > colors = Arrays.asList("Red", "Green", "Blue", "Pink", "Brown");
    System.out.println("Original list of strings (colors): " + colors);
    char startingLetter = 'B';
    // Count strings starting with a specific letter
    long ctr = colors.stream()
      .filter(s -> s.startsWith(String.valueOf(startingLetter)))
      .count();
    System.out.println("\nNumber of colors starting with '" + startingLetter + "': " + ctr);
    char startingLetter1 = 'Y';
    // Count strings starting with a specific letter
    ctr = colors.stream()
      .filter(s -> s.startsWith(String.valueOf(startingLetter1)))
      .count();
    System.out.println("\nNumber of colors starting with '" + startingLetter1 + "': " + ctr);
  }
}
```

## 6: Sort strings A-Z and Z-A using streams
Site Code:
```
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
  public static void main(String[] args) {
    List < String > colors = Arrays.asList("Red", "Green", "Blue", "Pink", "Brown");
    System.out.println("Original List of strings(colors): " + colors);
    // Sort strings in ascending order
    List < String > ascendingOrder = colors.stream()
      .sorted()
      .collect(Collectors.toList());

    // Sort strings in descending order
    List < String > descendingOrder = colors.stream()
      .sorted(Comparator.reverseOrder())
      .collect(Collectors.toList());

    System.out.println("\nSorted in Ascending Order: " + ascendingOrder);
    System.out.println("\nSorted in Descending Order: " + descendingOrder);
  }
}
```

## 7: Find max and min in list using streams 
Site Code:
```
import java.util.Arrays;
import java.util.List;

public class Main {
  public static void main(String[] args) {
    List < Integer > nums = Arrays.asList(1, 17, 54, 14, 14, 33, 45, -11);
    System.out.println("Original list of numbers: " + nums);
    // Find the maximum value
    Integer max_val = nums.stream()
      .max(Integer::compare)
      .orElse(null);

    // Find the minimum value
    Integer min_val = nums.stream()
      .min(Integer::compare)
      .orElse(null);

    System.out.println("\nMaximum value of the said list: " + max_val);
    System.out.println("\nMinimum value of the said list: " + min_val);
  }
}
```
## 8: Find 2nd smallest/largest using streams

Site Code:
```
import java.util.Arrays;
import java.util.List;

public class Main {
  public static void main(String[] args) {
    List < Integer > nums = Arrays.asList(1, 17, 54, 14, 14, 33, 45, -11);
    System.out.println("List of numbers: " + nums);
    // Find the second smallest element
    Integer secondSmallest = nums.stream()
      .distinct()
      .sorted()
      .skip(1)
      .findFirst()
      .orElse(null);

    // Find the second largest element
    Integer secondLargest = nums.stream()
      .distinct()
      .sorted((a, b) -> Integer.compare(b, a))
      .skip(1)
      .findFirst()
      .orElse(null);

    System.out.println("\nSecond smallest element: " + secondSmallest);
    System.out.println("\nSecond largest element: " + secondLargest);
  }
}
```

# Java Streams Practice Questions Part-2 : [Link](https://medium.com/@mehar.chand.cloud/java-stream-coding-interview-questions-part-1-dc39e3575727)

## 1: Find the longest string in a list of strings using Java streams: 
Site Code:
```
List < String > strings = Arrays.asList("apple", "banana", "cherry", "date", "grapefruit");

Optional < String > longestString = strings.stream().max(Comparator.comparingInt(String::length));
```

## 2:  Calculate the average age of a list of Person objects using Java streams:

Site Code:
```
List<Person> persons = Arrays.asList(
    new Person("Alice", 25),
    new Person("Bob", 30),
    new Person("Charlie", 35)
);
double averageAge = persons.stream()
                          .mapToInt(Person::getAge)
                          .average()
                          .orElse(0);
```

## 3: Check if a list of integers contains a prime number using Java streams:

Site Code:
```
public boolean isPrime(int number) {
    if (number <= 1) {
        return false;
    }
    for (int i = 2; i <= Math.sqrt(number); i++) {
        if (number % i == 0) {
            return false;
        }
    }
    return true;
}

private void printPrime() {
    List < Integer > numbers = Arrays.asList(2, 4, 6, 8, 10, 11, 12, 13, 14, 15);
    boolean containsPrime = numbers.stream()
        .anyMatch(this::isPrime);
    System.out.println("List contains a prime number: " + containsPrime);

}
```
## 4: Merge two sorted lists into a single sorted list using Java streams
Site Code:
```
List < Integer > list1 = Arrays.asList(1, 3, 5, 7, 9);
List < Integer > list2 = Arrays.asList(2, 4, 6, 8, 10);
List < Integer > mergedList = Stream.concat(list1.stream(), list2.stream())
    .sorted()
    .collect(Collectors.toList());
```
## 5: Find the intersection of two lists using Java streams:
Site Code:
```
List < Integer > list1 = Arrays.asList(1, 2, 3, 4, 5);
List < Integer > list2 = Arrays.asList(3, 4, 5, 6, 7);
List < Integer > intersection = list1.stream()
    .filter(list2::contains)
    .collect(Collectors.toList());
```

## 6: Find the kth smallest/largest element in an array using Java streams:
Site Code:
```
import java.util.*;
import java.io.*;
public class Main
{
	public static void main(String[] args) {
	int[] array = {
            4,
            2,
            7,
            1,
            5,
            3,
            6
        };
        int k = 3;

        int kthSmallest = Arrays.stream(array)
            .sorted()
            .skip(k - 1)
            .findFirst()
            .orElse(-1);
        System.out.println(kthSmallest);
        
         int kthLargest = Arrays.stream(array)
            .boxed()
            .sorted(Comparator.reverseOrder())
            .skip(k - 1)
            .findFirst()
            .orElse(-1);
        System.out.println(kthLargest);
    
	}
```
## 7: Given a list of transactions, find the sum of transaction amounts for each day using Java streams:
Site Code:
```
List < Transaction > transactions = Arrays.asList(
    new Transaction("2022-01-01", 100),
    new Transaction("2022-01-01", 200),
    new Transaction("2022-01-02", 300),
    new Transaction("2022-01-02", 400),
    new Transaction("2022-01-03", 500)
);

Map < String, Integer > sumByDay = transactions
    .stream()
    .collect(Collectors.groupingBy(Transaction::getDate,
        Collectors.summingInt(Transaction::getAmount)));
```
## 8: Given a list of strings, find the frequency of each word using Java streams:

Site Code:
```
import java.util.*;
import java.io.*;
import java.util.function.Function;
import java.util.stream.Collectors;
public class Main {
    public static void main(String[] args) {
        List < String > words = Arrays.asList("apple", "banana", "apple", "cherry",
            "banana", "apple");

        /* Way 1 */
        Map < String, Long > mp = words.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

        /* Way 2*/

        Map < String, Long > mp2 = words.stream()
            .collect(Collectors.toMap(
                Function.identity(),
                w - > 1 L, // initial value for each word
                Long::sum // merge function for duplicates
            ));
        System.out.println(mp);
        System.out.println(mp2);

    }
}
```

## 9: Implement a method to partition a list into two groups based on a predicate using Java streams:
Site Code:

```
List < Integer > numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9);
Map < Boolean, List < Integer >> partitioned = numbers
    .stream()
    .collect(Collectors.partitioningBy(n - > n % 2 == 0));
List < Integer > evenNumbers = partitioned.get(true);
List < Integer > oddNumbers = partitioned.get(false);
System.out.println("Even numbers: " + evenNumbers);
System.out.println("Odd numbers: " + oddNumbers);
```

## 10: Use Stream API to square each number in the list and collect the result into a new list
My Code:
```
import java.util.*;
import java.io.*;
import java.util.function.Function;
import java.util.stream.Collectors;
public class Main
{
	public static void main(String[] args) {
  
    
	List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
	    
	    /* Way 1*/
        List<Integer>squared=new ArrayList<>();
        numbers.stream().forEach(n-> squared.add(n*n));
        
        /* Way 2 */
        List<Integer>squared2=numbers.stream().map(n->n*n).toList();
        System.out.println(squared);
        System.out.println(squared2);
	}
}
```

## 11: Use Stream API to find the length of the longest name in the list.
My Code:
```
import java.util.*;
import java.io.*;
import java.util.function.Function;
import java.util.stream.Collectors;
public class Main {
    public static void main(String[] args) {

        List < String > names = Arrays.asList("Alice", "Bob", "Charlie", "David", "Eva");

        /* Way 1 */
        int ans = names.stream().max(Comparator.comparingInt(String::length)).get().length();
        System.out.println(ans);

        /* Way 2 */

        int ans2 = names.stream().mapToInt(String::length).max().orElse(0);
        System.out.println(ans2);

        /* Way 3 */

        int ans3 = names.stream().map(String::length)
            .reduce(0, Integer::max);
        System.out.println(ans3);

    }
}
```
## 12: Use Stream API to count the total number of distinct words (case-insensitive) in all the sentences.
My Code:
```
List<String> sentences = Arrays.asList(
                "Java Stream API provides a fluent interface for processing sequences of elements.",
                "It supports functional-style operations on streams of elements, such as map-reduce transformations.",
                "In this exercise, you need to count the total number of words in all sentences."
        );
        
    long ans=sentences.stream().flatMap(e->Arrays.stream(e.split(" ")))
            .distinct()
            .count();
    System.out.println(ans);
```

## 13: Use Stream API to find the concatenation of the first two words that have even lengths
My Code:
```
List < String > words = Arrays.asList("apple", "banana", "cherry", "date", "elderberry");
String ans = words.stream().filter(s - > s.length() % 2 == 0).limit(2).collect(Collectors.joining(""));
System.out.println(ans);
```

## 14: Use Stream API to find the sum of the squares of even numbers in the list.
My Code:
```
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
int ans=numbers.stream().filter(n->n%2==0).mapToInt(n->n*n).sum();
System.out.println(ans);
```

## 15: 

## Common Collectors in Java Streams

| Collector | Description | Example |
|----------|-------------|---------|
| `Collectors.toList()` | Collects elements into a `List` | `List<Integer> list = stream.collect(Collectors.toList());` |
| `Collectors.toSet()` | Collects elements into a `Set` (removes duplicates) | `Set<Integer> set = stream.collect(Collectors.toSet());` |
| `Collectors.toCollection()` | Collects elements into a custom collection | `LinkedList<Integer> ll = stream.collect(Collectors.toCollection(LinkedList::new));` |
| `Collectors.joining()` | Joins strings with optional delimiter/prefix/suffix | `"A,B,C"` |
| `Collectors.counting()` | Counts elements | `long count = stream.collect(Collectors.counting());` |
| `Collectors.summingInt()/ summingDouble / summingLong` | Sums integer values | `int sum = stream.collect(Collectors.summingInt(x -> x));` |
| `Collectors.averagingInt()/ Double / Long ` | Computes average | `double avg = stream.collect(Collectors.averagingInt(x -> x));` |
| `Collectors.maxBy()` | Finds max with comparator | `stream.collect(Collectors.maxBy(Integer::compare))` |
| `Collectors.minBy()` | Finds min with comparator | `stream.collect(Collectors.minBy(Integer::compare))` |
| `Collectors.groupingBy()` | Groups elements by key | `Map<String, List<Person>> map = stream.collect(groupingBy(Person::getCity));` |
| `Collectors.partitioningBy()` | Splits data into **true/false** groups | `Map<Boolean, List<Integer>> map = nums.stream().collect(partitioningBy(n -> n%2==0));` |
| `Collectors.mapping()` | Maps values inside a collector | `groupingBy(Person::getCity, mapping(Person::getName, toList()))` |
| `Collectors.reducing()` | Custom reduction during collect | `stream.collect(reducing(0, x->x, Integer::sum))` |
| `Collectors.toMap()` | Collects into a map | `toMap(Person::getId, Person::getName)` |
