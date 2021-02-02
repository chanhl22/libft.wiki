```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_calloc.c                                        :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/21 17:11:50 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/02/02 09:59:12 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 void    *ft_calloc(size_t count, size_t size)
 16 {
 17     void *ptr; //포인터 변수 선언 (리턴값이 void형이라서 void로 선언)
 18 
 19     if(!(ptr = (void*)malloc(size * count))) //동적 할당, size크기의 변수를 count개 저장할 수 있는 공간 할당, 
할당된 메모리의 시작에 대한 포인터를 반환하며 메모리가 충분하지 않는 경우에 반환되는 값은 NULL이다.
 20         return (NULL);
 21     ft_bzero(ptr, size * count); //0으로 채워주는 bzero함수 사용, bzero로 넘길 때 단위 하나당 byte크기와 count 단위 개수를 곱해서 넘겨야함                                                         
 22     return (ptr);
 23 }
```