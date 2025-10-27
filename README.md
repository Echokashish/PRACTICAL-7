1. Write a C# program to divide two numbers entered by the user. Handle the exception if the user tries to divide by zero. Use try and catch.

Code:
using System;
class Program
{
    static void Main()
    {
        try
        {
            Console.Write("Enter first number: ");
            int num1 = int.Parse(Console.ReadLine());
            Console.Write("Enter second number: ");
            int num2 = int.Parse(Console.ReadLine());
            int result = num1 / num2;
            Console.WriteLine($"Result: {result}");
        }
        catch (DivideByZeroException)
        {
            Console.WriteLine("Error: Cannot divide by zero!");
        }
    }
}
Output:  <img width="274" height="98" alt="image" src="https://github.com/user-attachments/assets/f15d737b-cd16-4a85-85d0-f93884a1c426" />

 
2. Write a C# program to access an element in an array of 5 integers. Handle the exception if the user enters an invalid index using try and catch.

Code:
using System;
class Program
{
    static void Main()
    {
        int[] numbers = { 10, 20, 30, 40, 50 };
        try
        {
            Console.Write("Enter index (0–4): ");
            int index = int.Parse(Console.ReadLine());
            Console.WriteLine($"Value at index {index}: {numbers[index]}");
        }
        catch (IndexOutOfRangeException)
        {
            Console.WriteLine("Error: Invalid index entered!");
        }
    }
}
Output:  <img width="384" height="98" alt="image" src="https://github.com/user-attachments/assets/a52b17c6-9807-4e76-9c16-637b977d4860" />

 



3. Write a C# program that asks the user to enter an integer. Handle the exception if the user enters a non-integer value (use FormatException).

Code:
using System;
class Program
{
    static void Main()
    {
        try
        {
            Console.Write("Enter an integer: ");
            int num = int.Parse(Console.ReadLine());
            Console.WriteLine($"You entered: {num}");
        }
        catch (FormatException)
        {
            Console.WriteLine("Error: Please enter a valid integer!");
        }
    }
}
Output: <img width="384" height="123" alt="image" src="https://github.com/user-attachments/assets/13b2f2bc-6791-4082-9fb8-6640854d43d6" />

 

4. Write a C# program that executes a block of code that may throw an exception, and always prints "Execution completed" at the end using a finally block.

Code:
using System;
class Program
{
    static void Main()
    {
        try
        {
            int[] arr = { 1, 2, 3 };
            Console.WriteLine(arr[5]); // This will cause an exception
        }
        catch (Exception ex)
        {
            Console.WriteLine("An error occurred: " + ex.Message);
        }
        finally
        {
            Console.WriteLine("Execution completed");
        }
    }
}
Output: <img width="984" height="85" alt="image" src="https://github.com/user-attachments/assets/93f1304c-48a8-4ff4-9bf7-25ff6eae2dae" />

 

5. Write a C# method that takes an integer as input. If the number is negative, throw an exception with the message "Negative numbers not allowed". Call this method from Main and handle the exception.

Code:
using System;
class Program
{
    static void CheckNumber(int num)
    {
        if (num < 0)
            throw new Exception("Negative numbers not allowed");
        else
            Console.WriteLine($"You entered: {num}");
    }
    static void Main()
    {
        try
        {
            Console.Write("Enter a number: ");
            int number = int.Parse(Console.ReadLine());
            CheckNumber(number);
        }
        catch (Exception ex)
        {
            Console.WriteLine("Error: " + ex.Message);
        }
    }
}
Output:  <img width="327" height="133" alt="image" src="https://github.com/user-attachments/assets/140c7c40-4852-46a0-b1ca-e031bcbb051f" />

 
