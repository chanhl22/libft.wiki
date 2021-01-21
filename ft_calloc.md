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
 17     void *prt;
 18 
 19     ptr = (void*)malloc(size * count);
 20     if (ptr == NULL)
 21 return (NULL);
 22     ft_bzero(ptr, count);
 23     return (ptr);
 24 }
```