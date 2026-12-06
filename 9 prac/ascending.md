

import java.util.Scanner;



public class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       int n, temp;



&#x20;       System.out.println("Enter the size of array:");

&#x20;       n = sc.nextInt();



&#x20;       int a\[] = new int\[n];



&#x20;       System.out.println("Enter array elements:");



&#x20;       for(int i = 0; i < n; i++)

&#x20;       {

&#x20;           a\[i] = sc.nextInt();

&#x20;       }



&#x20;       // Bubble Sort in Ascending Order

&#x20;       for(int i = 0; i < n - 1; i++)

&#x20;       {

&#x20;           for(int j = 0; j < n - 1 - i; j++)

&#x20;           {

&#x20;               if(a\[j] > a\[j + 1])

&#x20;               {

&#x20;                   temp = a\[j];

&#x20;                   a\[j] = a\[j + 1];

&#x20;                   a\[j + 1] = temp;

&#x20;               }

&#x20;           }

&#x20;       }



&#x20;       System.out.println("Array in Ascending Order:");



&#x20;       for(int i = 0; i < n; i++)

&#x20;       {

&#x20;           System.out.print(a\[i] + " ");

&#x20;       }



&#x20;       sc.close();

&#x20;   }

}



