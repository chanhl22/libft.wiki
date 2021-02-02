```
 13 #include "libft.h"
 14 
 15 int     length_of_int(int num)
 16 {
 17     int len;
 18 
 19     len = (num <= 0) ? 1 : 0; //num가 음수일때와 양수일때 -의 배열을 생각해야한다. 음수면 한칸 더 필요
 20     while (num != 0) //0이 아닐때까지, 음수 양수라서 부등호는 안됌
 21     {
 22         num = num / 10;
 23         len++;
 24     }
 25     return (len);
 26 }
 27 
 28 int     ft_abs(int num)   //음수일때는 모듈러 계산이 음수이므로 절대값을 씌워야함
 29 {
 30     return ((num < 0) ? -num : num);
 31 }
 32 
 33 char    *ft_itoa(int n)
 34 {
 35     char    *str;
 36     int     len;
 37     int     sign;
 38 
 39     len = length_of_int(n);
 40     if (!(str = (char*)malloc(sizeof(char) * (len + 1)))) //str에 동적 메모리 할당, 길이는 받는 n에 따라서 달라지기 때문에 따로 구해야함
 41         return (NULL);
 42     str[len] = '\0';   //문자열이니까 당연히 NULL추가
 43     len--; //추가한 문자열 앞에서 부터 하나씩 돌리기 위한 -1
 44     sign = (n < 0) ? -1 : 1; //부호 생각
 45     while (len >= 0) //len에 따라서 배열에 넣어줘야함, 3자리면 양수면 3칸 음수면 4칸
 46     {
 47         str[len] = ft_abs(n % 10) + '0'; //하나씩 넣어줌 (절대값 필요)
 48         n = ft_abs(n / 10); //n값도 바꿈
 49         len--;
 50     }
 51     if (sign == -1)
 52         str[0] = '-'; ////음수라면 마지막에 0칸에 넣어줘야함, 역으로 반복문을 돌았기 때문
 53     return (str);
 54 }
```