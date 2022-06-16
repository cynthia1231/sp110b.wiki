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
![zuyi](https://github.com/cynthia1231/sp110b/blob/master/zuyi.jpg)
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
> https://github.com/ccc-c/c6

> https://github.com/ccc-c/c6/wiki/vm

`$ gcc -w c6.c -o c6`  -w ➙ 忽略all警告 / -W ➙ 警告 / -Wall ➙ 出現all警告
`$ ./c6 -s test/hello.c`  -s ➙ 印出組合lang

### 自我編譯
#### c6.c
```c
int vm(int argc, char **argv) {
  int *t;
  // 虛擬機: setup stack
  bp = sp = (int *)((int)sp + poolsz);
  *--sp = EXIT;     // call exit if main returns
  *--sp = PSH; t = sp;
  *--sp = argc;     // 把 argc,argv 放入堆疊，這樣 main(argc,argv) 才能取得
  *--sp = (int)argv; 
  *--sp = (int)t;   // 推入返回點，最後 RET 時會跳回 t=sp 指定的位址，接著呼叫 EXIT 離開
  return run(pc, bp, sp);
}
```

## asm
1. sum
```asm
$ ./c6 test/sum.c
sum(10)=55
exit(0) cycle = 303
$ ./c6 -s test/sum.c
1: #include <stdio.h>
2: 
3: // sum(n) = 1+2+...+n
4: int sum(int n) {
5:   int s;
6:   int i;
7:   s=0;
    1:660098     ENT  2
    3:6600A8     LEA  -1   ## LEA是負的代表區域變數，-1代表第一個區域變數
    5:6600B8     PSH    
    6:6600C0     IMM  0
    8:6600D0     SI
8:   i=1;
    9:6600D8     LEA  -2
    B:6600E8     PSH
    C:6600F0     IMM  1
    E:660100     SI
9:   while (i <= n) {
    F:660108     LEA  -2
   11:660118     LI
   12:660120     PSH
   13:660128     LEA  2
   15:660138     LI
   16:660140     LE
   17:660148     BZ  0?
10:     s = s + i;
   19:660158     LEA  -1
   1B:660168     PSH
   1C:660170     LEA  -1
   1E:660180     LI
   1F:660188     PSH
   20:660190     LEA  -2
   22:6601A0     LI
   23:6601A8     ADD
   24:6601B0     SI
11:     i ++;
   25:6601B8     LEA  -2
   27:6601C8     PSH
   28:6601D0     LI
   29:6601D8     PSH
   2A:6601E0     IMM  1
   2C:6601F0     ADD
   2D:6601F8     SI
   2E:660200     PSH
   2F:660208     IMM  1
   31:660218     SUB
12:   }
13:   return s;
   32:660220     JMP  F:660108
   34:660230     LEA  -1  
   36:660240     LI
   37:660248     LEV
14: }
   38:660250     LEV    ## 離開副程式，回到呼叫點的下一個位置(43)
15:
16: int main() {
17:   printf("sum(10)=%d\n", sum(10));  ## 這裡呼叫副程式sum
   39:660258     ENT  0      ## 進入程式碼
   3B:660268     ADDR 0:6A00A0   ## ADDR 代表資料段第0個位置，6A00A0代表地址
   3D:660278     PSH         ## 推到堆疊...
   3E:660280     IMM  10     ## 載入立即值 n
   40:660290     PSH
   41:660298     JSR  1:660098  ## 前面代表回到第幾個指令，回到660098
   43:6602A8     ADJ  1      ## 調整堆疊，還原成呼叫sum之前的狀態
   45:6602B8     PSH         ## 推入 55
   46:6602C0     PRTF        ## 印出 55 # sum(10)，並拿出印出的數
   47:6602C8     ADJ  2		 ## 拿掉印出的內容，調整堆疊
18:   return 0;
   49:6602D8     IMM  0      ## 讓立即值 n = 0(return 0)
   4B:6602E8     LEV         ## 離開程式碼 return
19: }
   4C:6602F0     LEV
```

2. fib
```asm
$ ./c6 test/fib.c
f(7)=13
exit(8) cycle = 920

$ ./c6 -s test/fib.c
1: #include <stdio.h>
2: 
3: int f(int n) {
4:   if (n<=0) return 0;
    1:930098     ENT  0
    3:9300A8     LEA  2
    5:9300B8     LI
    6:9300C0     PSH
    7:9300C8     IMM  0
    9:9300D8     LE
    A:9300E0     BZ  0?
    C:9300F0     IMM  0
    E:930100     LEV
5:   if (n==1) return 1;
    F:930108     LEA  2
   11:930118     LI
   12:930120     PSH
   13:930128     IMM  1
   15:930138     EQ
   16:930140     BZ  0?
   18:930150     IMM  1
   1A:930160     LEV
6:   return f(n-1) + f(n-2);
   1B:930168     LEA  2  ## 載入區域變數，做n-1，0和1已經被用掉了，用在返回點和存儲bp
   1D:930178     LI      ## 載入整數n
   1E:930180     PSH     ## 推入2
   1F:930188     IMM  1  ## 做n-1
   21:930198     SUB
   22:9301A0     PSH
   23:9301A8     JSR  1:930098  ## 遞迴
   25:9301B8     ADJ  1
   27:9301C8     PSH     ## 為了做加法
   28:9301D0     LEA  2  ## 載入區域變數，做n-2
   2A:9301E0     LI
   2B:9301E8     PSH
   2C:9301F0     IMM  2  ## a = 2
   2E:930200     SUB     ## n-2  # n-a
   2F:930208     PSH 
   30:930210     JSR  1:930098  ## 遞迴
   32:930220     ADJ  1
   34:930230     ADD
   35:930238     LEV
7: }
   36:930240     LEV
8:
9: int main() {
10:   printf("f(7)=%d\n", f(7));
   37:930248     ENT  0
   39:930258     ADDR 0:9700A0
   3B:930268     PSH
   3C:930270     IMM  7
   3E:930280     PSH
   3F:930288     JSR  1:930098
   41:930298     ADJ  1
   43:9302A8     PSH
   44:9302B0     PRTF
   45:9302B8     ADJ  2
11: }
   47:9302C8     LEV
```

## 遞迴下降
`高級編譯器`
```c
void stmt() {
  int *a, *b;                         // 陳述 statement
  if (tk == If) {                     // if
    next();
    if (tk == '(') next(); else { printf("%d: open paren expected\n", line); exit(-1); }
    expr(Assign);
    if (tk == ')') next(); else { printf("%d: close paren expected\n", line); exit(-1); }
    *++e = BZ; b = ++e;
    stmt();
    if (tk == Else) {                 // else
      *b = (int)(e + 3); *++e = JMP; b = ++e;
      next();
      stmt();
    }
    *b = (int)(e + 1);
  }
  else if (tk == While) {             // while
    next();
    a = e + 1;                        // 記住位置
    if (tk == '(') next(); else { printf("%d: open paren expected\n", line); exit(-1); }
    expr(Assign);                     // 執行
    if (tk == ')') next(); else { printf("%d: close paren expected\n", line); exit(-1); }
    *++e = BZ; b = ++e;               // 記住next機器碼位置  
                                      // BZ是代表 0 的時候跳，這裡是跳出迴圈
    stmt();
    *++e = JMP; *++e = (int)a;        // 跳到a記住的位置
    *b = (int)(e + 1);                // exp失敗，跳離開
  }
  else if (tk == Do){
    next();
    a = e + 1;
    stmt();
    if (tk == While) next(); else { printf("%d: open while expected\n", line); exit(-1); }
    if (tk == '(') next(); else { printf("%d: open paren expected\n", line); exit(-1); }
    expr(Assign);
    if (tk == ')') next(); else { printf("%d: close paren expected\n", line); exit(-1); }
    if (tk == ';') next(); else { printf("%d: close ; expected\n", line); exit(-1); }
    *++e = BNZ; *++e = (int)a;        // BNZ是代表不是 0 的時候跳，這裡是跳入迴圈
  }
  else if (tk == Return) {            // return 
    next();
    if (tk != ';') expr(Assign);
    *++e = LEV;
    if (tk == ';') next(); else { printf("%d: semicolon expected\n", line); exit(-1); }
  }
  else if (tk == '{') {               // 區塊 {...}
    next();
    while (tk != '}') stmt();
    next();
  }
  else if (tk == ';') {               // ; 空陳述
    next();
  }
  else {                              // 指定 assign
    expr(Assign);
    if (tk == ';') next(); else { printf("%d: semicolon expected\n", line); exit(-1); }
  }
}
```
> 新增 `for` & `do while` 功能，需要在 `enum` +代號 和 `int compile` +字串

> if `c6` 看懂了... ➙創造自己lang ➙自己編譯 ➙自己做VM

***

# 0323w6
[asm review](https://gitlab.com/ccc110/sp/-/blob/master/05-asm/x86%E7%9A%84%E7%B5%84%E5%90%88%E8%AA%9E%E8%A8%80.md)
[example](https://cs.lmu.edu/~ray/notes/gasexamples/)
## gcc
`$ gcc -S footbar.c -o foobar_mac.s`

`$ gcc -S --verbose-asm footbar.c -o foobar_mac.s` 組合lang詳細註解

`$ gcc -O3 ` **優化**程式碼變到最短

`$ gcc -c -fPIC` 讓程式碼不用重新定位

## x86組合lang
### 參數: ¹rax 、 ²rdi 、 ³rdx 、 ⁴rcs 、 ⁵r7 、 ⁶r8
⁶ 之後放_stack_
`x86函數回傳值 ➙ rdx`
1. hello.s
```asm
# ----------------------------------------------------------------------------------------
# Writes "Hello, World" to the console using only system calls. Runs on 64-bit Linux only.
# To assemble and run:
#
#     gcc -c hello.s && ld hello.o && ./a.out
#
# or
#
#     gcc -nostdlib hello.s && ./a.out
# ----------------------------------------------------------------------------------------

        .global _start

        .text
_start:
        # write(1, message, 13)
        mov     $1, %rax                # system call 1 is write
        mov     $1, %rdi                # file handle 1 is stdout
        mov     $message, %rsi          # address of string to output
        mov     $13, %rdx               # number of bytes
        syscall                         # invoke operating system to do the write

        # exit(0)
        mov     $60, %rax               # system call 60 is exit
        xor     %rdi, %rdi              # we want return code 0
        syscall                         # invoke operating system to exit
message:
        .ascii  "Hello, world\n"
```
> 暫存器`esp`32bit、`rsp`64bit
```
EBP ➙ 框架暫存器(定位點)，函數執行完要退回去都可以用

use _sp_去跑位置，execute code
```
2. foobar.c
```c
#include <stdio.h>

int foobar(int a, int b, int c)
{
    int xx = a + 2;
    int yy = b + 3;
    int zz = c + 4;
    int sum = xx + yy + zz;

    return xx * yy * zz + sum;
}

int main()
{
    int r = foobar(77, 88, 99);
    printf("r=%d\n", r);
}
```

`$ gcc -fverbose-asm -S fib.c -o fib.s`

`https://eli.thegreenplace.net/2011/02/04/where-the-top-of-the-stack-is-on-x86`

```asm
    .file    "foobar.c"
    .text
    .globl    _foobar
    .def    _foobar;    .scl    2;    .type    32;    .endef
_foobar:
# 進入函數前置堆疊操作，每一個副程式都會有一個ebp
    pushl    %ebp     # 保存上一層的框架暫存器(stack位置)
    movl    %esp, %ebp     # 把目前位置設成ebp
    subl    $16, %esp     # 保留空間會根據區域變數多寡而變化
# int xx = a + 2;
    movl    8(%ebp), %eax  # a, tmp95  # eax = a   ## 8(%ebp)代表ebp上面8格位置
    addl    $2, %eax       #, tmp94    # eax = eax + 2 
    movl    %eax, -4(%ebp) # tmp94, xx # xx = eax
# int yy = b + 3;
    movl    12(%ebp), %eax # b, tmp99  # eax = b
    addl    $3, %eax       #, tmp98    # eax = eax + 3
    movl    %eax, -8(%ebp) # tmp98, yy # yy = eax
# int zz = c + 4;
    movl    16(%ebp), %eax # c, tmp103  # eax = c
    addl    $4, %eax       #, tmp102    # eax = eax + 4
    movl    %eax, -12(%ebp) # tmp102,zz # zz = eax
# int sum = xx + yy + zz;
    movl    -4(%ebp), %edx # xx, tmp104  # edx = xx 
    movl    -8(%ebp), %eax # yy, tmp105  # eax = yy
    addl    %eax, %edx # tmp105, D.1501  # edx = edx + eax 
    movl    -12(%ebp), %eax # zz, tmp109 # zz = eax
    addl    %edx, %eax  # D.1501, tmp108 # eax = eax + edx
    movl    %eax, -16(%ebp) # tmp108,sum # sum = eax
# return xx * yy * zz + sum;
    movl    -4(%ebp), %eax     # xx, tmp110 # eax = xx
    imull    -8(%ebp), %eax    # yy, D.1501 # eax = eax * yy
    imull    -12(%ebp), %eax   # zz, D.1501 # eax = eax * zz
    movl    %eax, %edx     # D.1501, D.1501 # edx = eax
    movl    -16(%ebp), %eax   # sum, tmp111 # sum = eax
    addl    %edx, %eax     # D.1501, D.1501 # eax = edx + eax
# 離開前的後置堆疊處理動作
    leave   # 把之前保留的框架暫存器恢復
    ret     # 跳回之前的返回點
    .def    ___main;    .scl    2;    .type    32;    .endef
    .globl    _main
    .def    _main;    .scl    2;    .type    32;    .endef
_main:
    pushl    %ebp     # 放入stack暫存點
    movl    %esp, %ebp     # 
    andl    $-16, %esp     #
    subl    $16, %esp     #  保留要stack的空間，在遞迴的時候，不會讓變數被蓋掉
    # 上面4行是固定的主程序操作
    call    ___main      #
    movl    $99, 8(%esp) #, 把 99 傳給 c
    movl    $88, 4(%esp) #, 把 88 傳給 b
    movl    $77, (%esp)  #, 把 77 傳給 a
    call    _foobar      #  呼叫 foobar (a=77,b=88,c=99)
    leave
    ret
    .ident    "GCC: (tdm-1) 5.1.0"
```
## 內嵌式組合lang
`OS啟動會需要組合lang，有時只需要一點點就會把他內嵌在C, Linux Core 有很多寫法`
1. inline.c
```c
#include <stdio.h>
#include <stdint.h>

int main(int argc, char **argv)
{
    int32_t var1=10, var2=20, sum = 0;
    asm volatile ("addl %%ebx,%%eax;"
                 : "=a" (sum)              /* output: sum = EAX */
                 : "a" (var1), "b" (var2)  /* inputs: EAX = var1, EBX = var2 */
    );
    printf("sum = %d\n", sum);
    return 0;
}
```
***

# 0330w7
## C 函式庫
```c
sudo apt install libgsl-dev
sudo apt-get install libblas-dev
gcc svd1.c -o svd1 -lgsl -lblas
./svd1
```

```c
yum install gsl-devel
yum install libblas-devel  // 對矩陣處理
yum install sqlite-devel   // use資料庫
```
> 如果使用MSYS2 安裝，use `pacman -S libgsl-dev`

## Makefile
`https://jasonblog.github.io/note/gunmake/makefile_zhong_de_,_%5E,__,__fu_hao.html`
```makefile
$@ ➙ 表示目標文件
$* ➙ 表示 targets 所指定的檔案(不包含副檔名)
$^ ➙ 表示所有的依賴文件
$< ➙ 表示第一個依賴文件
$? ➙ 表示比目標還要新的依賴文件列表
?= 語法 ➙ 若變數未定義，則替它指定新的值。
:= 語法 ➙ make 會將整個 Makefile 展開後，再決定變數的值。
```
```makefile
CC := gcc       # 如果有定義,就執行
CFLAGS = -std=c99 -O0
TARGET = run    # 宣告變數，使用需要加 $()

all: $(TARGET)  # all是make 指令下來第一個執行的目標，觸發 $(TARGET)

$(TARGET): sum.c main.c  # $^ 是 sum.c 和 main.c， $@ 是 TARGET
	$(CC) $(CFLAGS) $^ -o $@  # 執行指令 gcc -std=c99 -O0 sum.c main.c -o run

clean:          # 呼叫 make clean 就會清除所有執行檔案
	rm -f *.o *.exe $(TARGET) 
```
```makefile
CC := gcc
AR := ar
CFLAGS = -std=c99 -O0
TARGET = run
LIB = libstat.a

all: $(TARGET)

# $(TARGET) 觸發 $(LIB) 和 main.o
$(TARGET): $(LIB) main.o
	$(CC) $(CFLAGS) $^ -L ./ -lstat -o $@  # -L是gcc指令，連結函式庫

# $(LIB) 觸發 sum.o
$(LIB): sum.o
	$(AR) -r $@ $^

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# 上面的執行結果
# gcc -std=c99 -O0 -c sum.c -o sum.o
# ar -r libstat.a sum.o
# ar: creating libstat.a
# gcc -std=c99 -O0 -c main.c -o main.o
# gcc -std=c99 -O0 libstat.a main.o -L ./ -lstat -o run

clean:
	rm -f *.o *.a *.exe $(TARGET)
```

***

# ~~0406w8~~ `Ching Ming Fest`
***

# 0413w9
`https://speakerdeck.com/ccckmit/xi-tong-cheng-shi-di-10-zhang-zuo-ye-xi-tong`
## Operating System
`UNIX`__衍生出`Linux`、`macos`__、`windows`

## OS的五大功能模組
### 行程管理
```
打造出一個環境，讓任何程式都能輕易的執行，
而不會受到其他程式的干擾，就好像整台電腦完全接受該程式的指揮，
彷彿沒有其他程式存在一般。
```
### 記憶體管理
```
打造出一個方便的記憶體配置環境，
當程式需要記憶體時，只要透過系統呼叫提出請求，
就可以獲得所有的記憶體空間，完全不用去考慮其他程式是否存在，
或者應該用哪一個區域的記憶體等問題，
就好像整台電腦的記憶體都可以被該程式使用一般。
```
### 輸出入系統
```
將輸出入裝置包裝成系統函數，讓程式師不用直接面對複雜且多樣的裝置。
作業系統的設計者會定義出通用的介面，將這些硬體的控制包裝成系統函數，
讓輸出作業變得簡單且容易使用。
```
### 檔案系統
```
是輸出入系統的進一步延伸，主要是針對永久儲存裝置而設計的，
其目的是讓程式師與使用者能輕易的存取想要的資料，
而不需要考慮各種不同的儲存裝置的技術細節。
```

```
程式設計師只要透過作業系統所提供的 "檔案輸出入函數" ，
就能輕易的存取這些檔案。
```

```
一般使用者也只要透過 "命令列" 或 "視窗介面"，
就可以輕易地取得或儲存檔案，這是作業系統當中設計得非常成功的一個模組。
```
### 使用者介面
```
提供設計師與一般使用者一個方便的操作環境，
讓使用者感覺整台電腦都在其掌控之下，毫無障礙的運行者。
```

```
當使用者想要某個功能時，能夠很輕鬆的找到該功能以執行之。
```

```
在早期，使用者通常透過命令列介面以指令的方式使用電腦，但是這種方式並不容易使用。
```

```
當視窗介面被發明後，逐漸取代命令列介面，成為主要的使用者介面。
```
## 行程
`程式`程序員寫出來的文字行檔案。
`執行檔`在程式寫完後，使用編譯器或組譯器將程式轉換成可執行檔。
`行程`作業系統可以將執行檔載入到記憶體後開始執行，這個執行中的程式就稱為行程。

## 多工 Multtasking
`電腦與作業系統當中，具備同時執行多個程式的能力。`

### 協同式多工
`偽多工系統`，把多個程式一個一個執行。任何一個程式當機都會到導致系統失效。

### 單行程sys v.s 多工sys
![xingcheng](https://github.com/cynthia1231/sp110b/blob/master/xingcheng%20.jpg)

## 行程動作
1. 使用CPU `計算`
2. 使用Input/Output
![xc-dongzuo](https://github.com/cynthia1231/sp110b/blob/master/xc-dongcheng.jpg)
![xc-](https://github.com/cynthia1231/sp110b/blob/master/xc-.jpg)

## 排程
### 排程問題
`DEFINE`
```
當 "執行" 狀態的行程因為輸出入而暫停時，
假如系統當中有許多 "就緒" 的行程等待被執行。
那麼，到底哪一個行程應該被挑選出來執行呢? 
```
`IMPORTANCE`
```
是作業系統的效能關鍵so有很多排程的方法以解決此問題。
```
### 方法
- 基本排程方法
    1. 先做排程 FCFS (First-Come, First Served)
    2. 最短工作優先排程 SJF (Shortest Job First)
    3. 最短剩餘優先排程 SRF (Shortest Remaining First)
    4. 優先權排程 PS (Priority Scheduling)
    _5. 循環分時排程 RR (Round-Robin Scheduling)_
- 綜合性排程
    1. 多層佇列排程 (Multilevel Queue Scheduling)
    2. 多層反饋佇列排程 (Multilevel Feedback Queue Scheduling)

#### 循環分時排程 RR (Round-Robin Scheduling)
- `實務上最常使用的方法`
    - 為行程事先分配一個時間片段 T (Time Slice)，然後才切換到該行程中。
    - 切換到某行程之前，排程系統先設定 T 時間後應發生時間中斷，然後才將CPU的控制全交給該行程。
    - 一旦時間片段 T 被用盡之後，中斷就會發生，於是排程系統就能透過中斷取回CPU的控制權，然後切換到下一個行程，以防止某行程霸佔CPU過久而導致其他行程無法執行

## 內文切換
```md
當排程器選定下一個行程之後，必須進行 `內文切換` 的動作，將 CPU 交給該行程執行
```
```
內文切換是將一個行程從CPU中取出，換成另一個行程進入CPU執行的動作。
```
```
由於內文切換的動作經常發生，而且該動作進行時必須進行大量暫存器的存取，所以會以組合lang撰寫。
```
```
內文切換的動作與 CPU 的設計密切相關，往往因平台的不同，內文切換的程式碼也就完全不同，當OS配植入 (porting) 到另一個平台之時，內文切換的程式通常必須完全重寫。
```

## 資料共享方法
```
通常每一個程式都是一個行程，但也有可能一個程式會分類出多個行程。
```
```
但即便如此，各個行程之間通常是獨立執行的，互相之間不能共享資料。
```
```md
如果想要讓行程能共享某些資料，通常有下面兩種方式:
1. 讓行程之間能透過作業系統的通訊機制互相聯絡。
2. 使用執行緒 (Thread) 的機制取代行程，這些執行緒之間由於共用所有記憶體空間，因此可以共用全域變數。
```

## 執行緒 Thread
`DEFINE`
```md
- 又稱為輕量級的行程 (Light Weight Process)
- 執行緒之間會公用記憶體空間和相關資源
- 在切換時只需保存暫存器，切換動作相當快速
```
### 行程 vs 執行緒
|       | 行程      | 執行緒    |
|-------| --------- | ---------|
|記憶體  | `獨立`記憶體管理單元 | `公用`記憶體管理單元，像是函數|
|映射表  |`獨立`映射表，切換需更換|切換時無需更換|
|切換速度|slow|fast|

## 競爭狀況 & 臨界區間
```md
如果兩個執行緒 P1、 P2 同時修改某個變數 V1的值為 X1，X2，
那麼在修改完畢之後V1的直也可能是X1，也可能是X2，
甚至是其他值，這種不明確的情形被稱為 "競爭狀況" ，
而這些修改共用變數的程式區段則被稱為 "臨界區間" 。
```
## `解決辦法`行程同步機制
- 用途
    - 利用鎖定(互斥鎖)等方式，避免兩個行程同時進入臨界區間的可能性，以便防止競爭情況的發生，但如果程式寫的不好，有可能會發生死結的問題。
- 方法
    1. 禁止中斷
    2. 支援同步的硬體
    3. 利用 "號誌" 等 "鎖定機制"

## Memory management
### 用途
```
有效的管理記憶體除了能提高電腦效率之外，還可以保護電腦不受到駭客或惡意程式的入侵
```
### 分配 與 回收heap in C
> 分配 `malloc()`
> 回收 `free()`

### 分配策略
`最常用`
1. 最先符合法 First Fit : 
> 從串列開頭開始尋找，然後將所找到的第一個足夠大的區塊分配給該程式。
2. `下一個符合法 Next-Fit`: 
> 使用環狀串列的結構，每次都從上一次搜尋停止的點開始搜尋，然後將所找到的第一個足夠大的區塊分配給該程式。
3. 最佳符合法 Best-Fit : 
> 從頭到尾搜尋整個串列一遍，然後將大小最接近的可用區塊分配給該程式。
4. 最差符合法 Worst-Fit : 
> 將大小最大的區塊分配給該程式，以便留下較大的剩餘區塊給其他程序。

### 記憶體不足
`使用malloc()無法找到可用空加`
1. 直接回報錯誤
2. **處裡記憶體不足的狀況**

### 處理方法
1. 記憶體聚集法 Memory Compaction
> 將記憶體重新搬動，以便將分散的小型可用區塊聚集為大型可用區塊，然後再試圖分配使用程式的方法。但是記憶體聚集的代價非常高，需要耗費大量的時間搬移記憶體，因此在現代的系統中少被使用。
2. 垃圾蒐集法 Garbage Collection Algorithm
> 利用程式自動回收記憶體。在使用垃圾蒐集法的程式中，通常不需要由程式主動釋放記憶體，因為垃圾蒐集系統會在記憶體不足時被啟動，以蒐集記憶體中已經沒有被任何程式變數指到的記憶體區塊，然後再將這些區塊標示為可用區塊，以便回收使用。

> Java 的 JVM 與微軟的 .NET 平台都使用垃圾蒐集法。

### 記憶體管理單元 MMU
```
記憶體除了可以用來儲存資料外，還可以用來儲存程式，在程式被啟動之前，必須先被載入到記憶體中。
```
```
作業系統必須決定要將程式載入到哪裡? 特別是針對多工系統而言，作業系統必須有效的分配記憶體給各個行程，才能將更多的行程同時放入記憶體當中執行，提升多工的能力。
```
```
在管理記憶體的時候，通常需要硬體的MMU配合，才能有效管理記憶體，並防止異常的存取行為。
```
#### 常見 MMU硬體
- `重定位暫存器` 最簡單的暫存器，存在安全疑慮
![MMU-1](https://github.com/cynthia1231/sp110b/blob/master/MMU-1.jpg)
- `基底界線暫存器` 多了基底/界線功能，提供硬體保護措施
![MMU-2](https://github.com/cynthia1231/sp110b/blob/master/MMU-2.jpg)
- `分段表` 分段機制，含many基底界線暫存器
![MMU-3](https://github.com/cynthia1231/sp110b/blob/master/MMU-3.jpg)
- `分頁表` 分頁機制，一直讀分頁表速度會很慢，所以裡面有TLB，讀取速度會變快
![MMU-4](https://github.com/cynthia1231/sp110b/blob/master/MMU-4.jpg)

## 磁區結構
### 磁區分配
> 檔案系統在分配磁碟空間時，通常以一種固定大小的磁區為單位，進行區塊分配動作
### 組織方式
> 要管理這些磁區，必須使用下面兩種資料結構
1. 鏈結串列法 Linked List
    - 使用`結串列Linked List`紀錄可用區塊，鏈結法乃是在可用磁區中，紀錄下一個可用磁區的代號，將可用磁區一個一個串接起來。
    - 此結構的效率很差，較好的方法是將相鄰的磁區組成群組(Group)，而非單一區塊，這有助於縮短鏈結串列的長度，並藉由一次分配數個磁區而提升效率。因此鏈結串列的組織方法通常會採用磁區群組模式，而非單一磁區的鏈結方法。
2. **位元映射法 Bit mapped**
    - 以位元映射法紀錄可用區塊，將整個磁碟的映射位元儲存在數個磁區中。
    - 如果磁碟大小為 1G，而每個磁區大小為 1K，總共會有 1G/1K = 1M 個磁區。我們可以用 1M/8 = 0.125MB 的磁碟空間，儲存整個磁碟的位元映射地圖。由於每個磁碟大小為 1K，因此整個映射圖可以被放在 0~124 號磁區中，於是我們可以用 125 個磁區紀錄整顆硬碟的一百萬個磁區之使用狀況，效率非常高，是相當經濟且快速的實作方式。

### I/O sys
> 如果沒有輸出入系統，程式設計師就必須研究裝置的路線配置方式。假如裝置是採用記憶體映射機制連接到電腦上，程式設計師就必須知道記憶體映射的方式，包含每一個位元或元組在此映射機制下所代表的意義，然後才能開始撰寫程式，很容易導致錯誤和Bug的發生。
#### 主要目的
- 將複雜且多樣的輸出入裝置，透過函數包裝後，提供給程式設計師使用。
> open()、fopen()、write()、read()....
- 讓程式設計師很方便的使用這些輸出入函數，而不需要詳細了解輸出入裝置的運作方式和細節

### 驅動 sys
#### 介紹
```
控制輸出入裝置，以供作業系統與設計師呼叫使用的程式
```
```
驅動程式可以讓外部的程式碼跟作業系統交互，讓我們可以靈活的新增功能
```
#### 作業系統呼叫驅動程式的方法
```
驅動程式會將一些函數指標傳遞給作業系統，讓作業系統記住這些函數。
```
```
作業系統會在有該裝置的輸出入需求時，呼叫這些函數。
```
```
這種 "註冊-呼叫" 機制是驅動程式常用的方式。而這些函數通常被稱為反向呼叫函數 (Call Back Function)。
```

## Linux
### 基本架構
![linux](https://github.com/cynthia1231/sp110b/blob/master/linux.jpg)

### 行程管理
- 使用 `fork()` 分叉出新行程
- 使用 `execvp(prog, arg_list)` 將新行程替換為另一個程式(會把現在運行程式停掉，執行其他指令或程式)

### 執行緒
- 使用 `pthread` 函式庫
- 使用 `pthread_create()` 建立新執行緒
- 使用 `sleep()` 暫停一段時間

### 驅動程式
- 功能
> 所有的驅動程式必須支援檔案 (file) 的操作 (file_operations) ，以便將裝置偽裝檔案，供作業系統與應用程式進行呼叫。
- example
> 字元類的裝置 (Character Device; c)
    - 又被稱為串流裝置 Stream Device
    - 像是鍵盤、滑鼠、印表機等
    - 必須支援基本的檔案操作，像是 `open()、read()、ioctl()...`
    - 採用 `註冊-反向呼叫` 機制，掛載驅動程式

### 指令

> `ps` ➙ 可以查看行程

> `ps -all` ➙ 可以在Linux系統裡面看到所有的行程，作業系統的TTY通常是??，作業系統使用fork可以創造出多個行程，行程管理系統利用多工，讓很多行程可以一起運行。

> `kill PID` ➙ 可以針對行程的PID做刪除

> `gcc file -lpthread` ➙ 使用gcc編譯file，有用thread函式庫

***

# 0420w10
`https://github.com/ccc-c/minilisp`
`https://github.com/cccbook/sicpjs`
## 函數式編程 Functional programming
```c
return a == 1 ? a : b   // a = 1回傳a，否則回傳b
return a ? a : b        // a != 0 回傳a，否則回傳b

//return a ? a : b ? b : a 
return a ? a        
         : b ? b 
         : a 
if(a!=0){
	return a
}
else{
        if(b!=0) return b
	return a
}
```
### Pair
> 在雲端上最適合使用這種方式儲存。
> 資料結構很多都只要取到容器的頭和尾就可以完成，使用pair就可以完成
```c
function pair(x, y) {
    return m => m(x, y);
    // return function(m) { return m(x,y);}
}

function head(z) {
    return z((p, q) => p);
    // return z(function(p, q) {return p;})
}

function tail(z) {
    return z((p, q) => q);
}
```
`list = pair(1, pair(2, pair(3, pair(4 , null))))`

### Map
> 大數據分析很常用的方法 ➙ 先map(對all都做一個函數)再reduce
```c
const one_through_four = list(1, 2, 3, 4);
function map(fun, items) {
    return is_null(items)
    ? null
    : pair(fun(head(items)), map(fun, tail(items)));
}
var ten = map((x)=>x*10, one_through_four)
list_print(ten)  // 10, 20, 30, 40
```
### Lisp
`https://github.com/ccc-c/minilisp`
> `in wsl`使用minilisp來執行test.sh(指令)
```sp
('a)  ## 傳回 a
(+ 1 2)  ## 傳回 3
(- 3 5 7)  ## 傳回 -9


(cons 'a 'b)  ## 定義a是頭b是尾，像是pair的用法
(cons 'a (cons 'b (cons 'c ())))
(car '(a b c))  ## 取頭，可以得到a
(cdr '(a b c))  ## 取尾，可以得到(b c)

if在幹嘛 = =

(eq 'foo 'foo)  ## 判斷使否相等，傳回t或是f

(gensym)   ##會自己生成一個變數 gensym G__0 

((lambda (x) (+ x x x)) 3)   ## 3傳入到前面的x，裡面的3x是回傳值
```

***

# 0427w11
## race condition
> `in Linux` 如果程式碼在背景執行(使用&，加在執行檔後面)，無法`ctrl+C`需使用`kill`
1. race.c
```c
#include <stdio.h>
#include <pthread.h>

#define LOOPS 100000000
int counter = 0;

void *inc()
{
  for (int i=0; i<LOOPS; i++) {
    counter = counter + 1;
  }
  return NULL;
}

void *dec()
{
  for (int i=0; i<LOOPS; i++) {
    counter = counter - 1;
  }
  return NULL;
}


int main() 
{
  pthread_t thread1, thread2;

  pthread_create(&thread1, NULL, inc, NULL);
  pthread_create(&thread2, NULL, dec, NULL);

  pthread_join( thread1, NULL);
  pthread_join( thread2, NULL);
  printf("counter=%d\n", counter);    // not 0，between 1億 and -1億
                                      // cause of 組合lang，在程序互相交錯時，值會錯亂
    /*
    	R1 = C
    	R1 = R1 + 1
    	C = R1
    */
    /*
    	R1 = C
    	R1 = R1 -1
    	C = R1
    */
}

```
`需使用`
2. norace.c
```c
#include <stdio.h>
#include <pthread.h>

pthread_mutex_t mutex1 = PTHREAD_MUTEX_INITIALIZER;
#define LOOPS 100000
int counter = 0;

void *inc()
{
  for (int i=0; i<LOOPS; i++) {
    pthread_mutex_lock( &mutex1 );  // 採用互斥鎖的鎖定方式
    counter = counter + 1;
    pthread_mutex_unlock( &mutex1 );
  }
  return NULL;
}

void *dec()
{
  for (int i=0; i<LOOPS; i++) {
    pthread_mutex_lock( &mutex1 );
    counter = counter - 1;
    pthread_mutex_unlock( &mutex1 );
  }
  return NULL;
}


int main() 
{
	pthread_t thread1, thread2;

	pthread_create(&thread1, NULL, inc, NULL);
  pthread_create(&thread2, NULL, dec, NULL);

  pthread_join( thread1, NULL);
  pthread_join( thread2, NULL);
  printf("counter=%d\n", counter);  // 執行always 0
}
```

## 生產者消費者問題
```
也稱有限緩衝問題（Bounded-buffer problem），如果解決方法不夠完善，則容易出現死結的情況
```
> 生產者的主要作用是生成一定量的數據放到緩衝區中，然後重複此過程。與此同時，消費者也在緩衝區消耗這些數據。該問題的關鍵就是要保證生產者不會在緩衝區滿時加入數據，消費者也不會在緩衝區中空時消耗數據。

## 哲學家用餐問題
` 需要哲學家同時拿起叉子才會發生問題(死結)，這個代表很少發生的Bug，所以在偵測上也會比較麻煩。`
> 做以下兩件事情之一：吃飯，或者思考。

> 吃東西的時候，他們就停止思考，思考的時候也停止吃東西。餐桌上有五碗義大利麵，每位哲學家之間各有一支餐叉。因為用一支餐叉很難吃到義大利麵，所以假設哲學家必須用兩支餐叉吃東西。

## Fork
> 讓一個應用程式產生很多行程(process)，他有傳回值，假如return == 0 代表是新產生的process`
### posix
> 可移植作業系統介面(Portable Operating System Interface of UNIX，縮寫為 POSIX )，是一種標準
### process
> 行程，代表一個程式可以運行多次，執行一次多一個行程(有的也會出現多個行程)，行程大多運行在背景，使用ps可以查看process
1. fork2.c
```c
#include <stdio.h> 
#include <sys/types.h> 
#include <unistd.h>                       // linux環境下才可引入

int main() { 
    printf("%-5d : enter\n", getpid());  // getpid() 查看thread進行狀況
	/* 還沒有fork()，只有一個process
4100  : enter
    */
    fork();                              // 使用unistd.h，一個行程分叉成父子兩個行程
    printf("%-5d : after 1st fork\n", getpid());
	/* fork()一次，兩個個process 
4100  : after 1st fork
4101  : after 1st fork
	*/
    fork();                              // 兩個行程又分別分叉出兩對父子，所以變成四個行程。
    printf("%-5d : Hello world!\n", getpid());
    /* fork()兩次，四個process 
4100  : Hello world!
4102  : Hello world!
4101  : Hello world!
4103  : Hello world!
	*/
}
```

### 多工處裡
> 現在作業系統，一開始會執行`init`，後面會使用`fork`分出一個`shell`，讓我們可以使用指令控制電腦做其他事情。
> 有多工，在電腦運行應用程式當機的時候，只要`切``斷`fork的分支就可以，不用重新開機。

### exec
> process的切換
1. execvp1.c
```c
#include <stdio.h>
#include <unistd.h>

int main() {
  char *arg[] = {"ls", "-l", NULL };
  printf("execvp():before\n");
  execvp(arg[0], arg);          // unistd.h，可把 process 換成上面的指令 ls
  printf("execvp():after\n");   // test
}
```

### system

1. mysystem1.c
```
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h> 
#include <sys/wait.h>

int mysystem(char *arg[]) {
  if (fork()==0) {             // let child process exec ls -l, parent keep going
    execvp(arg[0], arg);       // child : exec("ls -l")
  }
  int status;
  wait(&status);               // wait ∞ fork來用，fork執行完才retrun
  return status;
}

int main() {
  char *arg[] = {"ls", "-l", NULL };
  mysystem(arg);
  printf("main end!\n");
}

```
2. system1.c
```c
#include <stdio.h>
#include <stdlib.h>

int main() {
  system("ls -l");              // c的原生函數，可以呼叫指令，不會結束到原生函數
  printf("main end!\n");
}
```

### Zombie
`記憶體會被占用`如果可以遠端讓別人的電腦使用fork指令，就會讓電腦爆炸(殭屍炸彈)
***
1. zombie.c
```c
#include <stdlib.h>
#include <sys/types.h>
#include <unistd.h>
int main () {
  pid_t child_pid;
  /* Create a child process. */
  child_pid = fork ();                  // 創造進程讓電腦產生垃圾
  if (child_pid > 0) {
    /* This is the parent process. Sleep for a minute. */
    sleep (60);
  } else {
    /* This is the child process. Exit immediately. */
    exit (0);  // child pocess become zombie
  }
  return 0;
}

```

# 0504w12
***

# 0511w13
***

# 0518w14
***

# 0525w15
***

# 0601w16
***

# 0608w17
***

# 0615w18