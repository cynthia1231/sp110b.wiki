# 0216w1

## Environment setting

### gcc、MSYS2、WSL

MSYS2 & WSL ➙ `windows`模擬`Linux` (佔用空間大)

WSL › MSYS2 › VS code

主要使用 ➙ gcc & C

> 生成.exe `step`

     高階lang ➙ 編譯器 ➙ 組合lang ➙ 組譯器 ➙ 目的碼 ➙ 連結器 ➙ .exe ➙ 載入器 ➙ Memory ➙➙ 開始執行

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


## C
### 動態分配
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


### Calculus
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
![assembler](https://github.com/cynthia1231/sp110b/blob/master/assembler.png)


### 原理
> 絕對定址

> 相對於PC定址


### 2階段組譯

1. 運算元轉換:
> * 指令名稱 ➙ 機器lang
> * ex. LD ➙ 00, ST ➙ 01

2. 參數:
> * 暫存器 ➙ 代號 / 符號 ➙ 機器位址
> * ex. R1 ➙ 1 / A ➙ 000C, B ➙ 0010

3. 資料:
> * 原始程式中-資料常數 ➙ 內部-機器碼
> * ex. 29 ➙ 001D

4. 目的碼產生:
> * 根據指令格式 ➙ 目的碼, OUTPUT to 目的檔

### 映像檔
> 最簡單目的碼
> 組合lang ➙ `組譯器` ➙ 映像檔 (相對定址)
![yingxiang](https://github.com/cynthia1231/sp110b/blob/master/yingxiang%20.jpg)

## 組譯器演算法
![zuyi]()
### 第一階段
`計算符號位址`
> 決定each`指令`memory大小 ➙ 計算each`行`位址 ➙ 儲存each`標籤&變數`位址
> * A ➙ 0x000C, B ➙ 0x0010

### 第二階段
`組譯指令 & 資料`
1. 指令OP ➙ 機器碼
> * LD ➙ 00, ST ➙ 01

2. 指令參數 ➙ 機器碼
> * R1 ➙ 1, B ➙ 000C

3. 資料定義指令 ➙ 位元值
> * WORD B 29 ➙ 0000001D

4. ➙ 目的碼 and OUTPUT

`https://www.slideshare.net/ccckmit/4-73472893`

## 連結 & 載入
### Introduction
#### 目的檔
- 由`程式機器碼` & `資料碼` 所組成的 `格式化檔案結構`
- if 外部標記
    -  MUST keep it to 連結時進行處裡
- 通常會有`程式段 .text`、`資料段 .data`、`BSS段 .bss`、`堆積段 .heap`、`堆疊段 .stack`，另外還有`除錯段`、`符號表`、`字串表` ...

#### 執行檔
- After finish connected
- **Windows**: `test.exe`, `csc.exe`... 與副檔名相關
- **Linux**: `a.out`, `test.o`... 寫在檔案裡

#### 連接器
- many目的檔`連結`one執行檔 的程式

#### 載入器
- 可執行檔`載入`到記憶體當中執行 的程式


### 載入器
`EASY WAY(for PIC)` 

> 1. 目的檔 載入 記憶體
> 2. COUNTER 設為 載入起始點
```py
Algorithm SimpleLoader
Input objFile  // 拿取目的檔
	memoryCode = loadFile(objFile);  // 把目的檔放入記憶體
	PC = memoryCode.startAddress;  // 把記憶體起始位置丟給PC
End Algorithm
```
`cons:`一旦crash掉，會陷入無窮迴圈 ➙ 設定載入時間，超時中斷

`https://www.slideshare.net/ccckmit/5-73472900`