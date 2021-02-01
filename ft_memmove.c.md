```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_memmove.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/14 17:06:43 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/02/01 21:45:26 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"                                                                        
 14 void    *ft_memmove(void *dest, const void *src, size_t len)
 15 {
 16     unsigned char   *dest_ptr;
 17     unsigned char   *src_ptr;
 18     size_t          i;
 19     
 20     if (!dest && !src) //NULL이 아닌 같은 포인터로 들어온 dest와 src의 경우에도 dest를 안전하게 리턴하기 때문에 둘 다 NULL로 같을 경우에도 안전하게 dest인 NULL을 리턴하기 위함이 아닌가 생각합니다…
 21         return (NULL);
 22     dest_ptr = (unsigned char*)dest;
 23     src_ptr = (unsigned char*)src;
 24     if (dest <= src)  //src 의 주소가 dest 보다 큰 값이면, src 의 처음 부터 count 만큼 dest 에 복사한다.
 25     {
 26         i = 0;
 27         while (i < len)
 28         {
 29             dest_ptr[i] = src_ptr[i];
 30             i++;
 31         }   
 32     }   
 33     else //src의 주소가 dest 보다 작은 값이면, src 의 마지막 데이터부터 한바이트씩 dest의 마지막 바이트부터 순서대로 복사한다.
 34     {
 35         while (len > 0)
 36         {
 37             dest_ptr[len - 1] = src_ptr[len - 1];
 38             len--;
 39         }   
 40     }   
 41     return (dest);
 42 }
```
오버랩을 방지하기 위해서 주소가 클때 작을때 나눠준다.

```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_memmove.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_memmove.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/14 17:06:43 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/02/01 22:04:21 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 void    *ft_memmove(void *dest, const void *src, size_t len)
 16 {
 17     size_t          i;
 18 
 19     if (!dest && !src)
 20         return (NULL);
 21     if (dest <= src)
 22     {
 23         i = 0;
 24         while (i < len)
 25         {
 26             ((unsigned char*)dest)[i] = ((unsigned char*)src)[i];                         
 27 i++;
 28 }
 29     }
 30     else
 31     {
 32 while (len > 0)
 33 {
 34 ((unsigned char*)dest)[len - 1] = ((unsigned char*)src)[len - 1];
 35 len--;
 36 }
 37     }
 38     return (dest);
 39 }
```
 ((unsigned char*)dest)[i] = ((unsigned char*)src)[i]; 포인터 주소값을 형변환 해야하므로 ()로 우선순위를 바꿔줌
