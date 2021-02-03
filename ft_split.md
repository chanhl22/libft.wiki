```
 13 #include "libft.h"
 14 
 15 int number_of_word(char const *s, char c)
 16 {
 17     int i;
 18     int count;
 19 
 20     i = 0;
 21     count = 0;
 22     while (s[i] != '\0')
 23     {
 24         if (s[i] == c)
 25         i++;
 26         else
 27         {
 28             count++;
 29             while (s[i] && s[i] != c)
 30                 i++;
 31         }
 32     }
 33     return (count);
 34 }
 35 
 36 char    *make_word(char *res, char const *s, int j, int word_len)
 37 {
 38     int i;
 39 
 40     i = 0;
 41     while (word_len > 0)   //실제로 쪼갠 단어들을 복사한다.
 42     {
 43         res[i] = s[j - word_len];  
 44         i++;
 45         word_len--;
 46     }
 47     res[i] = '\0';
 48     return (res);
 49 }
 50 
 51 char    **ft_split2(char **word, char const *s, char c, int num)
 52 {
 53     int i;
 54     int j;
 55     int word_len;
 56 
 57     i = 0;
 58     j = 0;
 59     word_len = 0;
 60     while (s[j] && i < num)  //여기서 num은 단어의 개수이다. 단어의 개수보다 작게 반복한다.
 61     {
 62         while (s[j] && s[j] == c)  //j는 s문자열에서 인덱스이다. 같거나 같지 않아도 무조건 1씩 증가해야한다.
 63             j++;
 64         while (s[j] && s[j] != c) //같지 않을때
 65         {
 66             j++;
 67             word_len++; // 우리가 넣어야하는 단어길이를 같이 증가시킨다.
 68         }
 69         if (!(word[i] = (char *)malloc(sizeof(char) * (word_len + 1)))) //실제로 포인터에 담아주어야하기 때문에 또 할당
 70             return (NULL);
 71         make_word(word[i], s, j, word_len); 실제로 쪼갠 단어를 포인터에 저장하는 함수
 72         word_len = 0; //다시 쪼갠 2번째 단어를 위해 0으로 초기화
 73         i++;
 74     }
 75     word[i] = NULL; //마지막에  NULL, 여기서 이중포인터라서 '\0'을 못쓴다. (에러가 나더라)
 76     return (word);
 77 }
 78 
 79 char    **ft_split(char const *s, char c)
 80 {
 81     char **word;
 82     int num;
 83         
 84     if (s == NULL) // 우선 s가 NULL일때 NULL을 리턴함
 85         return (NULL);
 86     num = number_of_word(s,c); //number_of_word함수는 들어온 문자열이 구분 문자를 기준으로 몇개로 나눠질지 갯수를 세는 함수 이다. 여기서 만약에 c가 NULL이라면 count가 1이 되어야 s가 그대로 나온다.
 87     if (!(word = (char**)malloc(sizeof(char*) * (num + 1)))) //이제 쪼갠 단어를 이중포인터에 저장해야한다. 그래서 동적할당을 해준다.
 88         return (NULL); //
 89     ft_split2(word, s, c, num); // 쪼갠 단어를 이중포인터에 저장하기 위해 실제로 문자열을 쪼개는 함수 호출
 90     return (word); 
 91 }
```