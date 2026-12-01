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


## Requisitos

- VirtualBox com uma VM MINIX 3.3.0 i386 (ISO `minix_R3.3.0-588a35b.iso`), disco de 16 GB e 2048 MB de RAM
- Fontes `minix-src-3.3.0.tar.gz` na [Wiki do MINIX 3](https://wiki.minix3.org/doku.php?id=www%3Adownload%3Astart), versão 3.3.0
- Pacote `set_proc_priority.tar` (arquivos alterados, `apply.sh`, `build.sh` e `user/test_set_proc_priority.c`)


Link do Youtube: [Link](https://youtu.be/yDOnKEwnZ1c)
