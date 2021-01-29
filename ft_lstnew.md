```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_lstnew.c                                        :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/29 10:57:19 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/29 15:28:59 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 t_list  *ft_lstnew(void *content)
 16 {
 17     t_list *node; 
 18 
 19     if (!(node = malloc(sizeof(t_list))))    //노드 생성
 20         return (NULL); 
 21     node->content = content;                 // 생성된 노드 다음의 노드
 22     node->next = NULL;                       // 다음은 노드가 없음(NULL)
 23     return (node);                                                                        
 24 }
```
새로운 구조체를 생성하고, content 에 입력 받은 요소를 담아 반환해주는 함수  
1. t_list 크기를 가진 새로운 구조체를 생성하고, 입력 받은 content 를 요소에 담아 반환해줌.  
2. next 에는 NULL을 담아주어야 함.  

```
typedef struct  s_list             // 연결 리스트의 노드 구조체
{
    void           *content;       // 데이터를 저장할 멤버
    struct s_list  *next;          // 다음 노드의 주소를 저장할 포인터
}                t_list;
```