```
  1 /* ************************************************************************** */
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_lstmap.c                                        :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/29 15:54:44 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/31 10:30:32 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 #include "libft.h"
 14 
 15 t_list *ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *))
 16 {
 17     t_list *new_list;
 18     t_list *curr;
 19     t_list *temp;
 20 
 21     if (!lst || !f)
 22         return (NULL);
 23     if (!(new_list = ft_lstnew(f(lst->content)))) // 1. lst로 받은 링크드리스트 각
 content에 f함수를 적용한 새로운 리스트를 만들고! -> 여기서 할당 실패하면 NULL 반환
 24         return (NULL); 
 25     curr = new_list; //1. 새로 만들어진 리스트를 curr 변수에 담아낸다. 
왜? f를 적용한 리스트의 첫 번째 주소의 값을 알아야 하기 때문 -> 실제 새로운리스트의 값이
 next의 값으로 바뀌면 안된다. (new_list의 실제 값이 반환이 되어야하는데 이거를 건들면 
이상한 값이 들어감)
 26     lst = lst->next; //1. lst = lst->next를 써야하는데 
왜 ?lst = lst->next 를 와일문 위에서, 와일문 안에서 두 번 쓴 이유 
->lst->next가 NULL이었을 경우 와일문 진입 못하게 하기 위해서.
NULL 인데 와일문 진입했을 경우 -> return NULL;  
NULL 이여서 와일문 진입 안 했을 경우 -> return (new_head) (헤드만 있는 연결 리스트)  
헤드만 있을 때 반환값이 달라진다!!!!  
 27     while (lst)
 28     {
 29         if (!(temp = ft_lstnew(f(lst->content))))  //1. 그리고 받은 리스트에서 next
값을 또 f로 바꿔서 어떤 변수(temp)에 넣어준다. (새로 또 변수를 만들어줘서 curr->next에 
합치기 위함)
 30         {
 31             ft_lstclear(&newlst, del); //문제가 생겼을때 삭제
 32             return (NULL);
 33         }
 34         curr->next = temp; // 그리고 새로만든 temp를 curr에 연결해준다.
 35         curr = temp; //연결해주고 curr의 주소값을 바꿔준다. 다음 노드에서 연결되게
 하기 위함
 36         lst = lst->next;  //그리고 또 가져오는 lst에서 lst->next로 다음 노드의 주소를
 저장한다. (다음 노드에 f를 적용하기 위함)
 37     }
 38     return (new_list);                                                                   
 39 }
```