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

***

# 0302w3

## Explain Code I
### 03-compiler
#### 00-gen
1. genEnglish.c
`/sp/03-compiler/00-gen/genEnglish.c`

```c
$ gcc genEnglish.c rlib.c

./a.exe
```
```c
#include "rlib.h"

// === EBNF Grammar =====  
// S = NP VP               //  Sentence
// NP = DET N              //  num. + n.
// VP = V NP               //  v. + num. + n.
// N = dog | cat           //  n.
// V = chase | eat         //  v.
// DET = a | the           //  art.

char* n[] = {"dog", "cat"};
char* v[] = {"chase", "eat"};
char* det[] = {"a", "the"};

void N() {
  printf("%s", randSelect(n, 2));  // (n陣列隨機選一，陣列大小)
}

void V() {
  printf("%s", randSelect(v, 2));
}

void DET() {
  printf("%s", randSelect(det, 2));
}

void NP() {
  DET();
  printf(" ");
  N();
}

void VP() {
  V();
  printf(" ");
  NP();
}

void S() {
  NP();
  printf(" ");
  VP();
  printf("\n");
}

int main() {
  timeSeed();  //用時間當作亂數種子
  S();
}

void DET() {
  printf("%s", randSelect(det, 2));
}

void NP() {
  DET();
  printf(" ");
  N();
}

void VP() {
  V();
  printf(" ");
  NP();
}

void S() {
  NP();
  printf(" ");
  VP();
  printf("\n");
}

int main() {
  timeSeed();
  S();
}

```

2. genExp.c (數學隨機運算式)
`/sp/03-compiler/00-gen/genExp.c`

```c
#include "rlib.h"

void E();
void T();
void F();

// === EBNF Grammar ===== 
// E=T ([+-] T)*          // [+-]: +或-    //()*: (內容可重複)
// T=F ([*/] F)? 
// F=[0-9] | (E)          // [0到9選擇一個] 或是 呼叫E (遞迴)

// argc 和 argv[] 接收到終端機的char，帶到main

int main(int argc, char * argv[]) {  
    timeSeed();
    // E();
    int i;
    for (i=0; i<10; i++) {
        E();
        printf("\n");
    }
}

// E=T ([+-] T)*
void E() {
    T();
    while (randInt(10) < 3) {
       printf("%c", randChar("+-"));
       T();
    }
}

// T=F ([*/] F)?
void T() {
    F();
    if (randInt(10) < 7) {
        printf("%c", randChar("*/"));
        F();
    }
}

// F=[0-9] | (E)
void F() {
    if (randInt(10) < 8) {
        printf("%c", randChar("0123456789"));
    } else {
        printf("(");
        E();
        printf(")");
    }
}
```
3. rlib.c
```c
#include "rlib.h"

// int randInt(int n):隨機傳回一個小於 n 的整數 (0,1,2..., n-1)
// 用法:randInt(5) 會傳回 0, 1, 2, 3, 4 其中之一

int randInt(int n) { // 隨機傳回一個小於 n 的整數 (0,1,2..., n-1)
  return rand() % n;
}

// int randChar(char *set):隨機傳回 set 中的一個字元
// 用法:randChar("0123456789") 會傳回一個隨機的數字

int randChar(char *set) { // 隨機傳回 set 中的一個字元
  int len = strlen(set);  // string.h
  int i = rand()%len;
  return set[i];
}

// int randSelect(char* array, int size):隨機傳回 array 中的一個字串
// 用法:randSelect({"dog", "cat"}, 2) 傳回二選一的字串

char *randSelect(char* array[], int size) {
  int i = rand()%size;
  return array[i];
}

void timeSeed() {  // 時間亂數種子
  long ltime = time(NULL);  // long = long int
  // printf("ltime=%ld\n", ltime);
  int stime = (unsigned) ltime/2; // 轉型態
  srand(stime);  // srand(time(NULL))
}
```
4. rlib.h  `.h檔可以讓其他.c檔案引用，need函式型態宣告`
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <time.h>

int randInt(int n);
int randChar(char *set);
char *randSelect(char* array[], int size);
void timeSeed();
```

***

# 0309w4
## Explain Code II
### 03-compiler
#### 01-exp0
1. EE.c
```c
#include <stdio.h>
void F();

// E = F
void E() {
  printf("E started\n");
  // E();
  F();
  printf("E finished\n");
}

// F = 'F'
void F() {
  printf("  F started\n");
  printf("    F\n");
  printf("  F finished\n");
}

int main() {
  E();
}
```


2. exp0.c
`編譯器程式碼(過程打印在終端機)，only 處理`單字元` ✔3+2  ✘30+2  ✘變數
```c
#include <stdio.h>
#include <assert.h>
#include <string.h>
#include <ctype.h>

int tokenIdx = 0;
char *tokens;                          // 紀錄位置(argv[1])

int E();
int F();

void error(char *msg) {
  printf("%s", msg);
  assert(0);
}

// 取得目前字元
char ch() {
  char c = tokens[tokenIdx];
  return c;
}

// 取得目前字元，同時跳到下一格
char next() {
  char c = ch();
  tokenIdx++;
  return c;
}

// ex: isNext("+-") 判斷下一個字元 + 或 -
int isNext(char *set) {
  char c = ch();
  return (c!='\0' && strchr(set, c)!=NULL);
}

// 產生下一個臨時變數代號，ex: 3 代表 t3。
int nextTemp() {
  static int tempIdx = 0;              // 會一直存在裡面，值不會改變(放在bss段)
  return tempIdx++;
}

// F =  Number | '(' E ')'
int F() { // Factor
  int f;
  char c = ch();
  if (isdigit(c)) {                   // 確認單一數字
    next(); // skip c
    f = nextTemp();
    printf("t%d=%c\n", f, c);
  } else if (c=='(') {                // '(' E ')'
    next(); // 把誇號去掉
    f = E();
    assert(ch()==')');                // 如果()的後面還是)就跳出程式
    next();
  } else {                            // 不是num也不是()就報錯
    error("F = (E) | Number fail!");
  }
  return f; 
}

// E = F ([+-] F)*
int E() {  
  int i1 = F();
  while (isNext("+-")) {
    char op=next();
    int i2 = F();
    int i = nextTemp();
    printf("t%d=t%d%ct%d\n", i, i1, op, i2);
    i1 = i;
  }
  return i1;
}

void parse(char *str) {
  tokens = str;
  E();
}

int main(int argc, char * argv[]) {
  printf("argv[0]=%s argv[1]=%s\n", argv[0], argv[1]);
  printf("=== EBNF Grammar =====\n");
  printf("E=F ([+-] F)*\n");
  printf("F=Number | '(' E ')'\n");
  printf("==== parse:%s ========\n", argv[1]);
  parse(argv[1]);
}
```

3.exp0var.c
`指令➙組合lang，✔單一字符，把結果變成hack CPU的組合lang，可以記憶變數(x+y)，but **only 判斷 + -**`
```c
#include <stdio.h>
#include <assert.h>
#include <string.h>
#include <ctype.h>

int tokenIdx = 0;
char *tokens;

int E();
int F();

void error(char *msg) {
  printf("%s", msg);
  assert(0);                             // 0 or false ➙ 強制退出 and 印出stack
}

char ch() {                              // 取得字符並傳回
  char c = tokens[tokenIdx];
  return c;
}

char next() {                            // next字符
  char c = ch();
  tokenIdx++;
  return c;
}

int isNext(char * set) {                 // 判斷next字符是否在集合裡面
  char c = ch(); 
  return (c!='\0' && strchr(set, c)!=NULL);
}

int nextTemp() {                         // creat新的臨時變數
  static int tempIdx = 0;
  return tempIdx++;
}

void genOp1(int i, char c) {
  printf("# t%d=%c\n", i, c);

  // t1=3 ➙ @3; D=A; @t1; M=D
  // t1=x ➙ @x; D=M; @t1; M=D

  printf("@%c\n", c);
  char AM = (isdigit(c)) ? 'A':'M';
  printf("D=%c\n", AM);
  printf("@t%d\n", i);
  printf("M=D\n");
}

void genOp2(int i, int i1, char op, int i2) {
  printf("# t%d=t%d%ct%d\n", i, i1, op, i2);
  // t0=t1+t2 ➙ @t1; D=M; @t2; D=D+M; @t0; M=D;

  printf("@t%d\n", i1);
  printf("D=M\n");
  printf("@t%d\n", i2);
  printf("D=D%cM\n", op);
  printf("@t%d\n", i);
  printf("M=D\n");
}

// F =  Number | ID | '(' E ')'
int F() {
  int f;
  char c = ch();
  if (isdigit(c) || (c>='a'&&c<='z')) {   // 這個可以處裡變數
    next(); // skip c
    f = nextTemp();
    genOp1(f, c);
  } else if (c=='(') { // '(' E ')'
    next();
    f = E();
    assert(ch()==')');                    // 如果()的後面還是)就跳出程式
    next();
  } else {
    error("F = (E) | Number fail!");
  }
  return f; 
}

// E = F ([+-] F)*
int E() {
  int i1 = F();
  while (isNext("+-")) {                 // 偵測到 +- ➙ next字符
    char op=next();                      // next字符
    int i2 = F();  
    int i = nextTemp();
    genOp2(i, i1, op, i2);
    i1 = i;
  }
  return i1;
}

void parse(char *str) {
  tokens = str;
  E();
}

int main(int argc, char * argv[]) {
  printf("=== EBNF Grammar =====\n");
  printf("E=F ([+-] F)*\n");
  printf("F=Number | ID | '(' E ')'\n");
  printf("==== parse:%s ========\n", argv[1]);
  parse(argv[1]);
}

```
#### 02-lexer
1. lexer.c
`詞彙掃描程式` `分辨字串(" ") & 字元` `可讀檔對檔案做分析`
```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define TMAX 10000000  
#define SMAX 100000

enum { Id, Int, Keyword, Literal, Char };

char *typeName[5] = {"Id", "Int", "Keyword", "Literal", "Char"};

char code[TMAX];
char strTable[TMAX], *strTableEnd=strTable;              // creat字符列表，pointer=迭代位置
char *tokens[TMAX];
int tokenTop=0;
int types[TMAX];

// define 函數會加上誇號()，函數的值會直接return到前面

#define isDigit(ch) ((ch) >= '0' && (ch) <='9')  

#define isAlpha(ch) (((ch) >= 'a' && (ch) <='z') || ((ch) >= 'A' && (ch) <= 'Z'))

int readText(char *fileName, char *text, int size) {     // use C 讀檔案
  FILE *file = fopen(fileName, "r");
  int len = fread(text, 1, size, file);
  text[len] = '\0';
  fclose(file);
  return len;
}

/* strTable =
#\0include\0"sum.h"\0int\0main\0.....
*/
char *next(char *p) {
  while (isspace(*p)) p++;

  char *start = p; //         include "sum.h"
                   //         ^      ^
                   //  start= p      p
  int type;
  if (*p == '\0') return NULL;
  if (*p == '"') {
    p++;
    while (*p != '"') p++;
    p++;
    type = Literal;
  } else if (*p >='0' && *p <='9') {                      // num
    while (*p >='0' && *p <='9') p++;
    type = Int;
  } else if (isAlpha(*p) || *p == '_') {                  // 變數名稱或keyword
    while (isAlpha(*p) || isDigit(*p) || *p == '_') p++;
    type = Id;
  } else {                                                // 單字元
    p++;
    type = Char;
  }
  int len = p-start;
  char *token = strTableEnd;                              // token紀錄開始位置
  // strncpy 可以把start的位置往後len copy 到前面的 starTableEnd(pointer)
  strncpy(strTableEnd, start, len);  
  strTableEnd[len] = '\0';                                // printf遇到自動停止
  strTableEnd += (len+1);                                 // 迭代到下一個位置
  types[tokenTop] = type;
  tokens[tokenTop++] = token;
  printf("token=%s\n", token);
  return p;
}

void lex(char *code) {                                    // 主要運行的地方
  char *p = code;
  while (1) {
    p = next(p);
    if (p == NULL) break;
  }
}

void dump(char *strTable[], int top) {
  for (int i=0; i<top; i++) {
    printf("%d:%s\n", i, strTable[i]);
  }
}

int main(int argc, char * argv[]) {
  readText(argv[1], code, sizeof(code)-1);
  puts(code);                                             // test
  lex(code);
  dump(tokens, tokenTop);
}
```

#### 03a-compiler
`CodeBlock的 **mingw32-make** 可編譯Makefile執行`
1. compiler.c
```c
#include <assert.h>
#include "compiler.h"

int E();
void STMT();
void IF();
void BLOCK();

int tempIdx = 0, labelIdx = 0;

#define nextTemp() (tempIdx++)
#define nextLabel() (labelIdx++)
#define emit printf

int isNext(char *set) {                        // 判斷next字符是否符合條件
  char eset[SMAX], etoken[SMAX];

  // 把set放入eset，可照著中間字串的形式 elif  el if
  // 加空格➙確認比對文字，通常用雜湊表

  sprintf(eset, " %s ", set);  
  sprintf(etoken, " %s ", tokens[tokenIdx]);
  return (tokenIdx < tokenTop && strstr(eset, etoken) != NULL);
}

int isEnd() {
  return tokenIdx >= tokenTop;
}

char *next() {
  // printf("token[%d]=%s\n", tokenIdx, tokens[tokenIdx]);
  return tokens[tokenIdx++];
}

char *skip(char *set) {
  if (isNext(set)) {
    return next();
  } else {
    printf("skip(%s) got %s fail!\n", set, next());
    assert(0);
  }
}

// F = (E) | Number | Id
int F() {
  int f;
  if (isNext("(")) { // '(' E ')'
    next(); // (
    f = E();
    next(); // )
  } else { // Number | Id
    f = nextTemp();
    char *item = next();
    emit("t%d = %s\n", f, item);
  }
  return f;
}

// E = F (op E)*
int E() {
  int i1 = F();
  while (isNext("+ - * / & | ! < > =")) {
    char *op = next();
    int i2 = E();
    int i = nextTemp();
    emit("t%d = t%d %s t%d\n", i, i1, op, i2);
    i1 = i;
  }
  return i1;
}

// ASSIGN = id '=' E;                          // 陳述句
void ASSIGN() {
  char *id = next();
  skip("=");                                   // 像cin.get()直接吃掉，沒有找到 就報錯
  int e = E();
  skip(";");
  emit("%s = t%d\n", id, e);
}

// WHILE = while (E) STMT
void WHILE() {                                 // 遞迴下降法，test
  int whileBegin = nextLabel();                // 讓compiler可用if goto 
  int whileEnd = nextLabel();
  emit("(L%d)\n", whileBegin);                 // printf
  skip("while");
  skip("(");
  int e = E();
  emit("if not T%d goto L%d\n", e, whileEnd);
  skip(")");
  STMT();
  emit("goto L%d\n", whileBegin);
  emit("(L%d)\n", whileEnd);
}

// STMT = WHILE | BLOCK | ASSIGN               // 主要判斷邏輯
void STMT() {
  if (isNext("while"))
    return WHILE();
  // else if (isNext("if"))
  //   IF();
  else if (isNext("{"))
    BLOCK();
  else 
    ASSIGN();
}

// STMTS = STMT*
void STMTS() {
  while (!isEnd() && !isNext("}")) {           // file & } 就結束
    STMT();
  }
}

// BLOCK = { STMTS }
void BLOCK() {
  skip("{"); 
  STMTS();
  skip("}");
}

// PROG = STMTS
void PROG() {
  STMTS();
}

void parse() {
  printf("============ parse =============\n");
  tokenIdx = 0;
  PROG();
}
```
> c4 code only 500 rows ( 編譯器精華 + many things of virtual machine )
https://github.com/ccc-c/c4/wiki/vm

> rubi 立即編譯: 機器碼 ➙ 記憶體 ➙ 執行
https://github.com/ccc-c/rubi/

***

# 0316w5
## C6
`https://github.com/ccc-c/c6`
```gcc
$ gcc -w c6.c -o c6     //-w ➙ 忽略all警告 / -W ➙ 警告 / -Wall ➙ 出現all警告
$ ./c6 test/hello.c
$ ./c6 -s test/hello.c  //加-s ➙ 印出組合lang
```
