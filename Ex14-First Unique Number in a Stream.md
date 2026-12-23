# Ex14 Tracking the First Unique Number in a Stream using LinkedHashMap

## AIM:
To implement a program that tracks the first unique (non-repeating) number in a stream of integers using a LinkedHashMap.

## Algorithm
1. Start the program.
2. Create a LinkedHashMap to store integers as keys and their frequency (count) as values.
3. Read or define a stream of integers (array of numbers).
4. For each integer in the stream:
5. If the number is not already in the map, insert it with count = 1.
6. If it exists, increment its count by 1.
7. After processing each element, find the first number in the LinkedHashMap with count = 1 (the first unique number).
8. Display the current stream and the first unique number.

## Program:
```
Program to tracks the first unique (non-repeating) number in a stream of integers using a LinkedHashMap.
Developed by: P PARTHIBAN
RegisterNumber:  212223230145
```
```java
import java.util.*;

public class FirstUniqueNumberStream {

    public static void processStream(int n, Scanner sc) {
        Map<Integer,Integer> map=new LinkedHashMap<>();
        for(int i=0;i<n;i++){
            int num=sc.nextInt();
            map.put(num,map.getOrDefault(num,0)+1);
            int firstUnique=-1;
            for(Map.Entry<Integer,Integer> entry:map.entrySet()){
               if(entry.getValue()==1){
                    firstUnique=entry.getKey();
                    break;
               }
            }
            if(firstUnique!=-1){
                System.out.println("First unique number: "+firstUnique);
            }
            else{
                System.out.println("No unique number");
            }
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        processStream(n, sc);
        sc.close();
    }
}

```

## Output:

<img width="841" height="572" alt="image" src="https://github.com/user-attachments/assets/98e6ecbf-957c-4622-a6d2-53c7a5c186cf" />


## Result:
The program successfully tracks and returns the first unique number at any point in the integer stream using a LinkedHashMap.
