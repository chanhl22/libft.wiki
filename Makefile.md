```
 13 FUNCTIONS = ft_memset.c ft_bzero.c ft_memcpy.c ft_memccpy.c ft_memmove.c \
 14             ft_memchr.c ft_memcmp.c ft_strlen.c ft_strlcpy.c ft_strlcat.c \
 15             ft_strchr.c ft_strnstr.c ft_strncmp.c ft_atoi.c ft_isalpha.c \
 16             ft_isdigit.c ft_isalnum.c ft_isascii.c ft_isprint.c ft_toupper.c \
 17             ft_tolower.c ft_calloc.c ft_strdup.c ft_substr.c ft_strjoin.c \
 18             ft_strtrim.c ft_split.c ft_itoa.c ft_strmapi.c ft_putchar_fd.c \
 19             ft_putstr_fd.c ft_putendl_fd.c ft_putnbr_fd.c\
 20 
 21 OBJS = $(FUNCTION0S:.c=.o)
 22 
 23 CC = gcc
 24 
 25 RM = rm -f
 26 
 27 CFLAGS = -Wall -Wextra -Werror
 28 
 29 NAME = libft.a
 30 
 31 all: $(NAME)
 32 
 33 $(NAME): $(OBJS)
 34     ar rcs $(NAME) $(OBJS)
 35 
 36 clean: $(RM) $(OBJS)
 37 
 38 fclean: $(RM) $(NAME)
 39 
 40 re: fclean all
 41 
 42 .PHONY: all clean fclean re bonus
```
1. FUCNTION 매크로 정의
2. OBJS 매크로 정의 - 매크로 치환을 이용해 .o로 바꿈
3. CC 매크로 정의
4. RM 매크로 정의
5. GFLAGS 매크로 정의
6. NAME 매크로 정의
7. all : $(TARGET) - 첫번째로 수행할 타겟, 정상적으로 종료하기 위함
8. 타겟파일을 만들기 위해 오브젝트들을 사용 (명령어로 실행)
9. 명령어 - 라이브러리를 만들기 위해서는 ar 유틸리티가 필요
10. 빌드 과정에서 생성된 파일을 삭제
11. 빌드 과정에서 생성된 파일을 삭제
12. 파일 삭제 후 다시 all 명령 실행
13. 해당 더미 타겟과 같은 이름의 파일이 존재하면 명령어 수행 안해서 대비책