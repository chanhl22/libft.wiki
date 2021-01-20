```
  1 /* ************************************************************************** */          
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_strnstr.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/18 14:08:38 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/20 12:26:30 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"         
 14 
 15 char    *ft_strnstr(const char *big, const char *little, size_t len)
 16 {
 17     size_t  little_len;    
 18     int     i;             
 19 
 20     if (little_len == 0)   // 길이가 0이라면 NULL이라는 뜻이니까 바로 big문자열 반환
 21         return ((char *)big);
 22     i = 0;                 
 23     while (big[i] != '\0')  // 널을 만나기 전까지 루프
 24     {
 25         if (big[i] == little[0]) // 만약 빅을 돌때 little과 같다면
 26             if (!ft_strncmp(big + i, little, little_len)) //strncmp를 사용해서 0을 반환할지 아닐지 정함
 27                 return ((char *)(big + i)); //같다면 같은 문자열부터 반환
 28         i++;
 29     }
 30     return (NULL); //아니라면 NULL
 31 }
```