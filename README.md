# Trabalho - MINIX
Atividade prática III Unidade de Sistemas Operacionais:
Implementação da chamada de sistema set_proc_priority(pid, priority).

**Trio:** Guilherme de Holanda, Jean Marota e Viviane Oliveira

## O que a syscall faz
 
```c
int set_proc_priority(pid_t pid, int priority);
```
 
| Aspecto | Comportamento |
| --- | --- |
| Entrada | `pid` > 0 e `priority` (nice) entre -20 e 20, inclusive |
| Sucesso | retorna `0` (confirmar com `getpriority`) |
| Falha | retorna `-1` e preenche `errno` (`EINVAL`, `ESRCH`, `EPERM`, `EACCES`) |

Link do Youtube: [Link](https://youtu.be/yDOnKEwnZ1c)
