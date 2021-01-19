```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_memcmp.c                                        :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/16 16:00:18 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/16 16:00:22 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 int ft_memcmp(const void *ptr1, const void *ptr2, size_t n)
 14 {
 15     unsigned char   *prt_srt1;
 16     unsigned char   *prt_str2;
 17     size_t          i;
 18 
 19     ptr_str1 = (unsigned char*)ptr1;
 20     ptr_srt2 = (unsigned char*)ptr2;
 21     i = 0;
 22     while (i < n) //n만큼 전부 비교함
 23     {
 24         if (ptr_str1[i] != ptr_str2[i])  //만약에 값이 같지 않다면
 25             return (ptr_str1[i] - ptr_str2[i]); //str1에서 str2를 뺀 값을 반환한다. str1이 크면 양수 작으면 음수
 26         i++;
 27     }
 28     return (0); //동일하다면 0이 반환된다.
 29 }
```
