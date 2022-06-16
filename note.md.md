# 0216w1

## Environment setting
### gcc、MSYS2、WSL

MSYS2 & WSL ➙ `windows`模擬`Linux` (佔用空間大)

WSL › MSYS2 › VS code

主要使用 ➙ gcc & C

> 生成.exe `step`
> > 高階lang ➙ 編譯器 ➙ 組合lang ➙ 組譯器 ➙ 目的碼 ➙ 連結器 ➙ .exe ➙ 載入器 ➙ Memory ➙➙ 開始執行

## How to use gcc
### EXECUTE `C`

```gcc
# 生成.exe
gcc hola.c -o hola

# 執行檔案
./hola

# 編譯 + 主譯 + 連結
gcc main.c sum.c -o run   
//使用到兩個.c，`main`必須 #include "sum.h"

# 組合lang .s + C .c一起
gcc main.c sum.s -o run
```
> sum.h
```c
int sum(int n);
```

### GENERATE 組合lang
```gcc
# `-S` 編譯成.s
gcc -S hola.c -o hola.s

gcc -S main.c -o main.s

# `-c` 組合lang .s ➙ 目的檔 .o  (hex) 
gcc -c hola.s -o hola.o   
```

> [gcc指令](https://gist.github.com/idhowardgj94/9a3a523e66f04ca87c3c41fa691128c5)


***

# 0223w2

## 動態分配
```c
malloc()   //分配動態矩陣、速度慢、usual自製

double n[7] = {0};

double *x = malloc(sizeof(n))   //set 動態矩陣大小

//malloc錯誤處理
if(x==NULL){
   printf("malloc FAIL");
   exit(1)

free(x);   //malloc ∞ free, otherwise 卡memory
```

## Calculus in C
```c
#include <stdio.h>
#include <math.h>

// f(x) = x^2 ; f'(x) = 2x; 
// f(x) = x   ; f'(x) = 1
// f(x) = x^3 ; f'(x) = 3x^2
// f(x) = x^k ; f'(x) = k x^{k-1}

#define dx 0.0001
#define k  5
#define pi 3.14159

double f(double x) {
//       return x*x;
       return x;
//     return x*x*x;
/*       double result = 1.0;
       int i;
       for (i=1; i<=k; i++) 
           result = result * x;
       return result;
*/
//       return sin(x);
}

double df(double x) {
       double dy = f(x+dx)-f(x);
       return dy/dx;
}

double intergal(double a, double b) {
       double sum=0.0;
       double x;
       for (x = a; x <=b; x+=dx) {
           sum += f(x)*dx;
       }
       return sum;
}

int main() {
    printf("f(2)=%f\n", f(2));
    printf("df(2)=%f\n", df(2));
    printf("integral(f, 0, 2)=%f\n", intergal(0.0, 3.0));
    system("pause");
}
```
`http://ccckmit.wikidot.com/ca:diffintegral`


## 組譯器
將 `組合lang ➙ 機器碼`
> 組合lang ➙ `組譯器` ➙ 目的檔 / .exe
![assembler]()

### 原理
> 絕對定址


> 相對於PC定址

`https://www.slideshare.net/ccckmit/4-73472893`
