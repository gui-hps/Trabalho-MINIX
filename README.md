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

**Fluxo resumido**: Aplicação → libc (_syscall) → IPC do microkernel → *PM* (valida e aplica permissões) → *SCHED* → kernel → resposta de volta à aplicação.

## Requisitos

- VirtualBox com uma VM MINIX 3.3.0 i386 (ISO `minix_R3.3.0-588a35b.iso`), disco de 16 GB e 2048 MB de RAM
- Fontes `minix-src-3.3.0.tar.gz` na [Wiki do MINIX 3](https://wiki.minix3.org/doku.php?id=www%3Adownload%3Astart), versão 3.3.0
- Pacote `set_proc_priority.tar` (arquivos alterados, `apply.sh`, `build.sh` e `user/test_set_proc_priority.c`)
- Pasta compartilhada do Windows com nome `prioridade`

## Passo a passo de execução


### 1. Montar a pasta compartilhada e extrair os fontes

sh

mount -t vbfs -o share=prioridade none /mnt

cd /usr

tar xzf /mnt/minix-src-3.3.0.tar.gz


### 2. Compilar primeiro o sistema original

Compile e reinicie o sistema ***antes*** de aplicar a syscall para separar as falhas causadas pelas mudanças de ambiente.


### 3. Extrair o pacote e aplicar as alterações

sh

cd /usr

tar xf /mnt/set_proc_priority.tar

sh /usr/set_proc_priority/apply.sh


O *apply.sh* confere os arquivos originais, faz backup em */usr/src/.set_proc_priority_backup* e copia os arquivos modificados.


### 4. Compilar o sistema modificado

sh

sh /usr/set_proc_priority/build.sh


Para acompanhar o progresso e guardar o log (e o status real do make):

sh

(make build MKUPDATE=yes; echo "STATUS=$?") 2>&1 | tee /usr/build-prioridade.log


Se a compilação for retomada, *MKUPDATE=yes* reaproveita o que já foi feito e *NOCLEANDIR=1* evita a limpeza geral.


### 5. Atualizar o PM carregado no boot

O boot precisa carregar o PM novo, a libc nova não basta.

sh

cd /usr/src/minix/servers/pm

make clean && make && make install

cp /service/pm /boot/minix_latest/mod03_pm

gzip -f /boot/minix_latest/mod03_pm

sync


### 6. Reiniciar e escolher o sistema novo

sh

reboot


No monitor de boot, escolha *2. Start latest MINIX 3*.


### 7. Compilar e rodar o teste

cd /usr/set_proc_priority/user
make
./test_set_proc_priority


O teste precisa ser executado como root.


## Saída esperada

*Processo filho: PID=252; nice inicial=0*

*Depois de set_proc_priority(pid, 10): nice=10*

*Faixa invalida e PIDs zero/negativo: EINVAL confirmado.*

*PID encerrado: ESRCH confirmado. Teste concluido com sucesso.*


(O valor do PID varia a cada execução.)


## Arquivos alterados (relativos a /usr/src)

| Arquivo | Função |
| --- | --- |
| minix/include/minix/callnr.h | Reserva PM_SET_PROC_PRIORITY em PM_BASE + 48 e ajusta NR_PM_CALLS para 49 |
| minix/servers/pm/table.c | Liga o identificador ao tratador do_set_proc_priority |
| minix/servers/pm/proto.h | Protótipo do novo tratador |
| minix/servers/pm/misc.c | Valida PID e faixa de nice, reutiliza do_getsetpriority |
| minix/lib/libc/sys/set_proc_priority.c | Função pública e mensagem IPC para o PM (arquivo novo) |
| minix/lib/libc/sys/Makefile.inc | Inclui a nova função na libc |
| include/unistd.h | Protótipo para programas de usuário |


## Funcionamento do Sistema

Vídeo no Youtube: [Link](https://youtu.be/yDOnKEwnZ1c)
