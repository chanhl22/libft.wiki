```
  1 /* ************************************************************************** */          
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_calloc.c                                        :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/21 17:11:50 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/21 17:21:18 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 void    *ft_calloc(size_t count, size_t size)
 16 {
 17     void *ptr; //포인터 변수 선언 (리턴값이 void형이라서 void로 선언)
 18 
 19     ptr = (void*)malloc(size * count); //동적 할당, size크기의 변수를 count개 저장할 수 있는 공간 할당
 20     if (ptr == NULL)
 21        return (NULL);
 22     ft_bzero(ptr, count); //0으로 채워주는 bzero함수 사용
 23     return (ptr); //포인터 반환
 24 }
```