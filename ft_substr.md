```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_substr.c                                        :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/22 20:40:36 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/27 15:11:08 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 char    *ft_substr(char const *s, unsigned int start, size_t len)
 16 {
 17     size_t  i;
 18     char    *ptr;
 19 
 20     if (s == NULL) //하위문자열이 null이라면 null반환
 21         return (NULL);
 22     if (!(ptr = (char*)malloc(sizeof(*s) * (len + 1)))) //복사해줄 새로운 메모리를 할당해줌, 만들어진 문자열이 null이라면 null반환
 23         return (NULL);
 24     i = 0;
 25     if (start < (unsigned int)len) //src의 길이보다 start값이 더 클 경우 return 
(NULL)이 아니고 return (ft_strdup("")); 이런식으로 빈 문자열을 리턴해줘야합니다
 26     {
 27         while (i < len) //자를 길이보다 작을때
 28         {
 29             ptr[i] = s[start + i]; //새로 할당한 메모리에 시작 인덱스부터 복사해준다
 30             i++;
 31         }
 32     }                                                                                     
 33     ptr[i] = '\0'; //마지막에 널 추가
 34     return (ptr); //포인터 반환
 35 }
```