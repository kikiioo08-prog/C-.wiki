**c#프로그래밍**

# C# 연산자와 조건문 정리

## 1. 산술 연산자 

int a = 10, b = 3;

* Console.WriteLine(a + b);  // 덧셈 -> 13  

* Console.WriteLine(a - b);  // 뺄셈 -> 7  

* Console.WriteLine(a * b);  // 곱셈 -> 30  

* Console.WriteLine(a / b);  // 나눗셈 -> 3  

* Console.WriteLine(a % b);  // 나머지 -> 1

## 2. 비교 연산자
int x = 5, y = 10;

* Console.WriteLine(x == y);  // false  

* Console.WriteLine(x != y);  // true  

* Console.WriteLine(x > y);   // false  

* Console.WriteLine(x < y);   // true  

* Console.WriteLine(x >= 5);  // true  

* Console.WriteLine(y <= 5);  // false* 

## 3. 논리 연산자
bool a = true, b = false;

* Console.WriteLine(a && b); // AND -> false  

* Console.WriteLine(a || b); // OR  -> true  

* Console.WriteLine(!a);     // NOT -> false

## 4. 대입 연산자 
int num = 10;

* num += 5;   // num = num + 5 -> 15  

* num -= 3;   // num = num - 3 -> 12  

* num *= 2;   // num = num * 2 -> 24  

* num /= 4;   // num = num / 4 -> 6  

* num %= 5;   // num = num % 5 -> 1

## 5. 조건문
* if / else if / else
```
int score = 85;

if (score >= 90)
{
    Console.WriteLine("A 학점");
}
else if (score >= 80)
{
    Console.WriteLine("B 학점");
}
else
{
    Console.WriteLine("C 학점 이하");
}
```
*  switch
```
int day = 3;

switch (day)
{
    case 1:
        Console.WriteLine("월요일");
        break;
    case 2:
        Console.WriteLine("화요일");
        break;
    case 3:
        Console.WriteLine("수요일");
        break;
    default:
        Console.WriteLine("기타 요일");
        break;
}

