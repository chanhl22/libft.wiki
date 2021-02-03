```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_strlcat.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/16 18:24:19 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/18 10:43:17 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 size_t  ft_strlcat(char *dst, const char *src, size_t size)
 16 {
 17     size_t i;
 18     size_t s_len;
 19     size_t d_len;
 20 
 21     i = 0;
 22     s_len = ft_strlen(src); //길이를 담을 변수
 23     d_len = ft_strlen(dst); // ''
 24     if (size == 0) //size가 0이면 strlen(src) + size 를 반환해야한다.
 25         return (s_len); //그래서 s_len만 반환
 26     while (src[i] != '\0' && d_len + i < size - 1) //src에 데이터가 있고, 
d_len가 size보다 작아야하는데 
여기서 size는 dst 길이 + 붙일 데이터 길이 + NULL이므로 NULL이 포함되어 있다. 
NULL을 제외해준다.
 27     {
 28         dst[d_len + i] = src[i];
 29         i++;
 30     }                                                                                     
 31     dst[d_len + i] = 0; //NULL을 붙여준다.
 32     if (d_len < size) //size가 더 클때 반환값이 다르다.
 33         return (d_len + s_len);
 34     return (size + s_len); //size가 작을 때 반환값
 35 }
```
src가 goods일때
src는 5이고 size가 6이라면 dst의 반환 문자열은 goods 그대로 나온다. while 조건문을 거치지 않고 마지막 조건문을 거쳐 바로 리턴이 된다.
만약 size가 5라면 조건문을 통과하지 않고 바로 리턴을 해주면 된다.
