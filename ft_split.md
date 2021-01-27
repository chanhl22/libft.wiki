```
  1 /* ************************************************************************** */          
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_split.c                                         :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/26 11:52:43 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/27 18:00:18 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 int number_of_word(char const *s, char c)
 16 {
 17     int i;
 18     int count;
 19 
 20     i = 0;
 21     if (*s == '\0')
 22         return (NULL);
 23     while (s[i] != '\0')
 24     {
 25         if (s[i] == c)
 26             count++;
 27             i++;
 28     }
 29     return (count);
 30 }
 31 
 32 int length_of_word(char const *s, char c)
 33 {
 34     int len;
 35 
 36     len = 0;
 37     while (s[len] != '\0' && s[len] != c)
 38        len++;
 39     return (len);
 40 }
 41 
 42 char **ft_split(char const *s, char c)
 43 {
 44     char **word;
 45     int i;
 46     int num;
 47     
 48     num = number_of_word(s,c); //단어의 개수
 49     i = 0; 
 50     word = (char**)malloc(sizeof(char) * (num + 1)); //단어의 개수 malloc 할당
 51     while (i < num) //단어의 개수보다 작을 때 반복문
 52     {
 53         while (*s == c) //같은 문자 c가 있으면 포인터 한칸 이동
 54             s++;
 55         len = length_of_word(s,c) //나뉜 단어의 길이
 56         word[i] = (char*)malloc(sizeof(char) * (len + 1)) //단어의 길이만큼 malloc
 57         ft_strlcpy(word[i], s, len + 1); //복사
 58         i++;
 59     }
 60     word[i] = '\0';
 61     return (word);
 62 }
```