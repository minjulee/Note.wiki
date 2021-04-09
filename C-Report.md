/*
#include "2-3.h" // 2-3.h 헤더 파일 포함(같은 폴더나 특정 폴더에 존재해야함)
// 사용자 헤더 파일 2-3.h에 stdio.h 파일을 포함시켰으므로 다시 포함해 줄 필요 없음

void main() { // main 함수 실행
	int add_result, sub_result; // 2개의 정수형 변수 선언
	printf("10과 5를 더하면 %d이다. \n", ADD(10, 5)); // 2-3.h 에서 정의된 ADD 함수를 사용하고 결과값을 출력한다.
	printf("10에서 5를 빼면 %d이다. \n", SUB(10, 5)); // 2-3.h 에서 정의된 SUB 함수를 사용하고 결과값을 출력한다.
} // main 함수 종료

*/

/*
#include <stdio.h> // printf()와 sizeof()를 사용하기 위한 헤더 파일 포함
#define IN "원의 반지름은 100입니다. \n" // IN은 "원의 반지름은 100입니다. \n" 라는 문자열로 정의
#define PI 3.1415926535			      // PI는 3.1415926535 의 숫자로 정의
#define AREA(X) (PI*(X)*(X))          // AREA(X) 함수는 PI와 입력받은 X의 제곱으로 정의
#define OUT printf("원의 면적을 구하고 프로그램을 종료합니다. \n") // OUT은 문자열 출력 함수로 정의
void main() // main 함수 실행
{
	printf("%s \n", IN); // 상단에서 정의된 IN 문자열 출력
	printf("원의 면적은 %10.5f입니다. \n\n", AREA(100)); // 정의된 AREA(X) 함수에 100을 입력받고 결과물을 문자열과 함께 출력
	OUT; // 정의된 OUT 함수 호출
} // main 함수 종료
*/


/*
#include <stdio.h> // printf()와 sizeof()를 사용하기 위한 헤더 파일 포함
void main() { // main 함수 시작
	printf("char 자료형 크기 : %d byte byte\n", sizeof(char)); // char 자료형 크기를 출력한다
	printf("signed char 자료형 크기 : %d byte\n", sizeof(signed char)); // signed char 자료형 크기를 출력한다
	printf("unsigned char 자료형 크기 : %d byte\n", sizeof(unsigned char)); // unsigned char 자료형 크기를 출력한다
	printf("short 자료형 크기 : %d byte\n", sizeof(short)); // short 자료형 크기를 출력한다
	printf("short int 자료형 크기 : %d byte\n", sizeof(short int)); // short int 자료형 크기를 출력한다
	printf("signed short 자료형 크기 : %d byte\n", sizeof(signed short)); // signed short 자료형 크기를 출력한다
	printf("unsigned short 자료형 크기 : %d byte\n", sizeof(unsigned short)); // unsigned short 자료형 크기를 출력한다
	printf("int 자료형 크기 : %d byte\n", sizeof(int)); // int 자료형 크기를 출력한다
	printf("signed int 자료형 크기 : %d byte\n", sizeof(signed int)); // signed int 자료형 크기를 출력한다
	printf("unsigned 자료형 크기 : %d byte\n", sizeof(unsigned)); // unsigned 자료형 크기를 출력한다
	printf("unsigned int 자료형 크기 : %d byte\n", sizeof(unsigned int)); // unsigned int 자료형 크기를 출력한다
	printf("long 자료형 크기 : %d byte\n", sizeof(long)); // long 자료형 크기를 출력한다
	printf("long int 자료형 크기 : %d byte\n", sizeof(long int)); // long int 자료형 크기를 출력한다
	printf("signed long 자료형 크기 : %d byte\n", sizeof(signed long)); // signed long 자료형 크기를 출력한다
	printf("unsigned long 자료형 크기 : %d byte\n", sizeof(unsigned long)); // unsigned long 자료형 크기를 출력한다
	printf("unsigned long int 자료형 크기 : %d byte\n", sizeof(unsigned long int)); // unsigned long int 자료형 크기를 출력한다
	printf("long long 자료형 크기 : %d byte\n", sizeof(long long)); // long long 자료형 크기를 출력한다
	printf("long long int 자료형 크기 : %d byte\n", sizeof(long long int)); // long long int 자료형 크기를 출력한다
	printf("signed long long 자료형 크기 : %d byte\n", sizeof(signed long long)); // signed long long 자료형 크기를 출력한다
	printf("signed long long int 자료형 크기 : %d byte\n", sizeof(signed long long int)); // signed long long int 자료형 크기를 출력한다
	printf("unsigned long long 자료형 크기 : %d byte\n", sizeof(unsigned long long)); // unsigned long long 자료형 크기를 출력한다
	printf("unsigned long long int 자료형 크기 : %d byte\n", sizeof(unsigned long long int)); // unsigned long long int 자료형 크기를 출력한다
	printf("float 자료형 크기 : %d byte\n", sizeof(float)); // float 자료형 크기를 출력한다
	printf("double 자료형 크기 : %d byte\n", sizeof(double)); // double 자료형 크기를 출력한다
	printf("long double 자료형 크기 : %d byte\n", sizeof(long double)); // long double 자료형 크기를 출력한다
} // main 함수 종료

*/


/* 이 프로그램은 두 수를 키보드로 입력받아 곱의 결과를 출력하는 프로그램이다 */

/* 도입부 */
/*
#include <stdio.h> // printf()와 scanf()를 사용하기 위한 헤더 파일 포함
#pragma warning(disable:4996) // 권장하지 않는 함수 사용에 대한 경고 메시지 무시

int a, b, c; // 정수를 저장하는 전역 변수 선언
int product(int x, int y); // 사용자 전역 함수 선언

void main() { // main() 함수 시작	
	printf("Enter a number between 1 and 100 : "); // 첫 번째 수 입력 안내문 출력
	scanf("%d", &a);							   // 정수형 수를 변수 a 입력	
	printf("Enter another number between 1 and 100 : "); // 두 번째 수 입력 안내문 출력
	scanf("%d", &b);							         // 정수형 수를 변수 b 입력		
	c = product(a, b);									 // product 사용자 함수를 실행
	printf("%d * %d = %d \n", a, b, c);					 // a,b,c 변수 값이 포함된 문자열을 출력
}	// main() 함수 종료

// 두 수의 곱을 계산하여 돌려주는 사용자 함수
int product(int x, int y) { // 두 개의 정수형 파라미터를 입력받는 product 사용자 함수
	return (x * y);		    // 입력받은 두 정수를 곱하고 결과값을 반환한다
}
*/

/* 예제 : Hello 출력하기  
*  파일이름 : Hello.c
*  수정일자 : 2021년 04월 09일
*  작성자   : 이민주
*
#include <stdio.h>       // 헤더파일추가
void main()              // 반환 없는 main 함수 시작
{
    printf("Hello \n");  // Hello 문자열 출력
}
// main 함수 종료
*/
#include <stdio.h>			// 헤더 파일 포함
#define ADD(x, y)((x)+(y))  // 두 수를 입력받아 더하는 ADD 함수 정의
#define SUB(x, y)((x)-(y))  // 두 수를 입력받아 빼는 SUB 함수 정의

