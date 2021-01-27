```
 13 #include "libft.h"
 14 
 15 int length_of_int(int num)
 16 {
 17     int len;
 18 
 19     len = (num < 0) ? 1 : 0; //num가 음수일때와 양수일때 -의 배열을 생각해야한다. 음수면 한칸 더 필요
 20     while (num != 0) //0이 아닐때까지, 음수 양수라서 부등호는 안됌
 21     {
 22         num = num / 10;
 23         len++;
 24     }
 25     return (len);
 26 }
 27 
 28 char *ft_itoa(int n)
 29 {
 30     char *str;
 31     int len;
 32     int sign;
 33 
 34     len = length_of_int(n);
 35     if (!(str = (char*)malloc(sizeof(char)*(len + 1))))  //str에 동적 메모리 할당, 길이는 받는 n에 따라서 달라지기 때문에 따로 구해야함
 36         return (NULL);
 37     str[len] = '\0'; //문자열이니까 당연히 NULL추가
 38     sign = (n < 0) ? -1 : 1; //부호 생각
 39     while (len >= 0) //len에 따라서 배열에 넣어줘야함, 3자리면 양수면 3칸 음수면 4칸
 40     {
 41         str[len] = n % 10 + '\0'; //하나씩 넣어줌
 42         n = n / 10; //n값도 바꿈
 43         len--;
 44     }
 45     if (sign == -1)
 46         str[0] = '-'; //음수라면 마지막에 0칸에 넣어줘야함, 역으로 반복문을 돌았기 때문
 47     return (c);                                                                           
 48 }
```