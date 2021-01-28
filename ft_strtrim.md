```
  1 /* ************************************************************************** */          
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_strtrim.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/28 21:33:51 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/28 21:40:39 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 char    *ft_strtrim(char const *s1, char const *set)
 16 {
 17     size_t  begin; //문자를 제거하기 위해서 시작 포인트와 끝 포인트를 잡는다
 18     size_t  end;
 19     char    *result;
 20     int     i;
 21 
 22     if (!s1)
 23         return (NULL);
 24     if (!set)
 25         return (ft_strdup(s1)); //반환하면 그대로 나와야함
 26     begin = 0;
 27     while (s1[begin] != '\0' && ft_strchr(set, s1[begin])) //문자열 내에 일치하는 문자가 있는지 검사 (존재하지 않으면 NULL반환)
 28         begin++;
 29     end = ft_strlen(s1);
 30     while (end > start && ft_strchr(set, s1[end - 1])) //인덱스를 찾을때 0부터 시작하니 1을 빼야함, 문자 일치 검사
 31     {
 32         end--;
 33     }
 34     if (!(result = (char*)malloc(sizeof(char) * (end - begin + 1))))  //할당을 해줌
 35         return (NULL);
 36     i = 0;
 37     while (begin < end) //end가 더 클때 문자를 복사해야한다.
 38         result[i++] = s1[start++];
 39     result[i] = '\0';
 40     return (result);
 41 }
```