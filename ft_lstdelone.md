```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_lstdelone.c                                     :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/29 15:53:49 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/30 00:09:11 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 void    ft_lstdelone(t_list *lst, void (*del)(void *))
 16 {
 17     if (!del)    // lst 나 del 이 비어있을 경우, 함수를 종료함.
 18         return ;
 19     if (lst)
 20     {
 21         del(lst->content); // del = 노드를 삭제할 때 content에 적용할 함수, 
 22         free(lst); // 그리고 요소를 free시킨다 (함수가 그렇게 쓰이는거니까)
 23         lst = NULL;  // free 후에도 메모리에는 이전 값이 남아있기 때문에 0으로 초기화를 해주는 것이 좋음                                                                     
 24     }
 25 }
```  
1. del = 노드를 삭제할 때 content에 적용할 함수  
	content가 동적할당된 포인터인 경우 보통 free를 전달해주는 것 같습니다  
ft_lstdelone(lst, free); // del로 free를 사용   
ft_lstdelone(lst, myfunction); // del로 내가만든 myfunction 사용  
구조체 안에 void *content의 자료형이 어떤게 들어 올지 모름, int가 될수도 있고 char형이 될 수도 있지만 연결리스트의 content 로 들어갈수도 있다.  
2. 만약에 del매개변수에 free가 들어간다면 free(lst->content) == del(lst->content)  
3. 그러니까 del함수포인터로 노드의 요소를 적용한다.  
4. 그리고 요소를 free시킨다 (함수가 그렇게 쓰이는거니까)  
