```
 13 #include "libft.h"
 14 
 15 char    *ft_substr(char const *s, unsigned int start, size_t len)
 16 {
 17     size_t  i;
 18     char    *prt;
 19 
 20     if (s == NULL) //하위문자열이 null이라면 null반환
 21         return (NULL);
 22     prt = (char*)malloc(sizeof(*s) * (len + 1)); //복사해줄 새로운 메모리를 할당해줌
 23     if (str == NULL) //만들어진 문자열이 null이라면 null반환
 24         return (NULL);
 25     i = 0;
 26     while (i < len) //자를 길이보다 작을때
 27     {
 28         prt[i] = s[start + i]; //새로 할당한 메모리에 시작 인덱스부터 복사해준다
 29         i++;
 30     }
 31     str[i] = '\0'; //마지막에 널 추가
 32     return (ptr); //포인터 반환
 33 }
```