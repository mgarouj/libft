<div align="center">

# 📚 libft

**My own C standard library — the foundation of every 42 project that follows.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)
![Norminette](https://img.shields.io/badge/norminette-passing-success?style=for-the-badge)

</div>

---

## 📖 About

**libft** is the first project of the 42 common core. The goal is to re-implement a set of functions from the C standard library (`libc`), plus extra utility functions and a linked-list toolkit, and package them as a static library: `libft.a`.

No external functions are allowed except `malloc`, `free` and `write` — everything is built from scratch.

## 🧩 Functions

<details>
<summary><b>Part 1 — Libc functions</b></summary>

| Character checks | Strings | Memory | Conversion |
|---|---|---|---|
| `ft_isalpha` | `ft_strlen` | `ft_memset` | `ft_atoi` |
| `ft_isdigit` | `ft_strlcpy` | `ft_bzero` | `ft_toupper` |
| `ft_isalnum` | `ft_strlcat` | `ft_memcpy` | `ft_tolower` |
| `ft_isascii` | `ft_strchr` | `ft_memmove` | |
| `ft_isprint` | `ft_strrchr` | `ft_memchr` | |
| | `ft_strncmp` | `ft_memcmp` | |
| | `ft_strnstr` | `ft_calloc` | |
| | `ft_strdup` | | |

</details>

<details>
<summary><b>Part 2 — Additional functions</b></summary>

| Function | Description |
|---|---|
| `ft_substr` | Extract a substring from a string |
| `ft_strjoin` | Concatenate two strings into a new one |
| `ft_strtrim` | Trim a set of characters from both ends |
| `ft_split` | Split a string by a delimiter into an array |
| `ft_itoa` | Convert an integer to a string |
| `ft_strmapi` | Apply a function to each char, building a new string |
| `ft_striteri` | Apply a function to each char in place |
| `ft_putchar_fd` / `ft_putstr_fd` / `ft_putendl_fd` / `ft_putnbr_fd` | Write to a file descriptor |

</details>

<details>
<summary><b>Bonus — Linked lists</b></summary>

| Function | Description |
|---|---|
| `ft_lstnew` | Create a new node |
| `ft_lstadd_front` / `ft_lstadd_back` | Add a node at the start / end |
| `ft_lstsize` | Count the nodes |
| `ft_lstlast` | Return the last node |
| `ft_lstdelone` / `ft_lstclear` | Free one node / the whole list |
| `ft_lstiter` | Apply a function to every node |
| `ft_lstmap` | Build a new list by mapping a function |

</details>

## 🛠️ Build

```bash
git clone https://github.com/mgarouj/libft.git
cd libft
make          # builds libft.a
make bonus    # adds the linked-list functions
make clean    # removes object files
make fclean   # removes objects + libft.a
make re       # rebuilds everything
```

## 🚀 Usage

```c
#include "libft.h"

int main(void)
{
    char **words = ft_split("hello from libft", ' ');
    ft_putendl_fd(words[2], 1);   // -> libft
    return (0);
}
```

```bash
cc main.c -L. -lft -o demo && ./demo
```

---

<div align="center">Made with ☕ by <a href="https://github.com/mgarouj">mgarouj</a> at 1337 / 42 Network</div>
