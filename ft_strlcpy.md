```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_strlcpy.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/13 22:28:11 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/02/01 23:52:28 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 size_t  ft_strlcpy(char *dest, const char *source, size_t destsize)
 16 {
 17     size_t i;
 18     size_t j;
 19 
 20     i = 0;
 21     j = 0;
 22     if (dest == 0 || source == 0)  //해도 되고 안해도 된다.                                                       
 23         return (0);
 24     if (destsize > 0) //size가 0이면 src의 길이만 리턴시키고 dst는 아무런 수정도 가하면 안된다.
 25     {
 26         while (source[j] && j < destsize - 1) //길이를 계산했을 때 dest에는 NULL이 포함되어 있으므로 destsize-1만큼 source의 문자가 복사된다.
 27         {
 28              dest[j] = source[j];
 29              j++;
 30         }
 31         dest[j] = '\0'; //널 추가
 32     }
 33     while (source[i]) //리턴값을 위한 i구하기
 34         i++;
 35     return (i);
 36 }
```