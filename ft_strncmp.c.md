```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_strncmp.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/20 11:49:50 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/02/01 23:11:49 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 int ft_strncmp(const char *s1, const char *s2, size_t n)
 16 {
 17     unsigned char *ptr_s1;
 18     unsigned char *ptr_s2;
 19     size_t i;
 20 
 21     ptr_s1 = (unsigned char *)s1;
 22     ptr_s2 = (unsigned char *)s2;
 23     i = 0;
 24     while (s1[i] != '\0' && s2[i] != '\0' && i < n && ptr_s1[i] == ptr_s2[i]) // s1과 s2가 null이 아닐때, n으로 카운트를 해야하므로 0~n-1까지 찾아야한다. 그리고 str2개의 문자가 같다면
 25     {                                                                                     
 26             i++;
 27     }
 28     if (i == n) //i = n이라면 함수의 반환값인 0을 리턴 (비교한 값이 동일하면 0반환)
 29         return (0);
 30     return (ptr_s1[i] - ptr_s2[i]); //같지 않다면 0이 아닌 반환값 리턴
 31 }
```