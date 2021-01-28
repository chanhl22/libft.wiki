```
 13 #include "libft.h"
 14 
 15 void    ft_putchar_fd(char c, int fd)
 16 {
 17     write (fd, &c, 1);                                                                    
 18 }
```
기본적으로 할당받는 파일 디스크립터  
0번 : 표준 입력(Standard Input)      / STDIN_FILENO  
1번 : 표준 출력(Standard Output)   / STDOUT_FILENO  
2번 : 표준 에러(Standard Error)      / STDERR_FILENO  
그러므로 우리가 생성하는 파일 디스크립터들은 3번 부터 차례대로 할당받게된다.  
쉽게 생각하면, 파일 디스크립터는 파일을 다루기 위해서 해당파일의 주소를 참조하여 접근하는 형태라고 생각하면 된다.  