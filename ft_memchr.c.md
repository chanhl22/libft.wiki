```                                                                                        
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_memchr.c                                        :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/16 17:12:08 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/02/01 17:55:20 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 void    *ft_memchr(const void *ptr, int value, size_t n)
 16 {
 17     unsigned char   *ptr_str;
 18     size_t          i;
 19     unsigned char   c;
 20 
 21     ptr_str = (unsigned char*)ptr;
 22     c = (unsigned char)value; ////함수 내부적으로 한 바이트씩 비교하기 때문에 값을 unsigned char로 변환해 사용
 23     i = 0;
 24     while (i < n)                                                                         
 25     {
 26         if (ptr_str[i] == c) //함수 내부적으로 한 바이트씩 비교하기 때문에 값을 unsigned char로 변환해 사용
 27             return ((void*)ptr_str + i); //메모리 블록에서 value 와 일치하는 값이 있다면 그 곳의 주소를 리턴
 28         i++;
 29     }
 30     return (NULL);
 31 }
```