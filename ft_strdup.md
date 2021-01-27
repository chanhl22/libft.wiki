```
  1 /* ************************************************************************** */          
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_strdup.c                                        :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/21 16:06:21 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/21 17:23:47 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 char    *ft_strdup(const char *s1)
 16 {
 17     char    *s2;
 18     int     i;
 19 
 20     if (s1 == NULL)
 21         return (NULL);
 22     s2 = (char*)malloc(sizeof(char) * (ft_strlen(s1) + 1));
 23     if (s2 == NULL)
 24         return (NULL);
 25     i = 0;
 26     while (s1[i] != '\0')
 27     {
 28         s2[i] = s1[i];
 29         i++;
 30     }                                                                                     
 31     s2[i] = 0;
 32     return (s2);
 33 }
```