# jsystem-devlog

## 22/12/2026, dia 8

O JSystem ligou e escreveu o próprio nome na tela.

Entre o dia 1 e hoje eu só estudei C. Fiz 13 programinhas em três semanas e fui ficando com preguiça das sessões, porque o sistema não andava. No dia 17 mudei o plano: agora toda sessão constrói alguma coisa do JSystem, e eu aprendo a teoria quando preciso dela.

Hoje faltou luz e só comecei às 21h17.

Quando o PC liga, a BIOS lê os primeiros 512 bytes do disco e olha se os dois últimos são 55 AA. Se forem, ela pula para o código que está ali. É esse pedaço que eu escrevi, em Assembly.

Primeiro apareceu só um J. Depois tentei colocar "JS" de uma vez e não deu, porque o registrador que eu estava usando (o `al`) guarda uma letra só. Resolvi repetindo as duas linhas que escrevem na tela. Para o nome inteiro fiz um laço: ele pega uma letra, escreve, passa para a próxima e para quando encontra um zero. Código e texto deram 26 bytes, e o resto dos 512 é quase tudo zero.

Também tirei o 55 AA de propósito. O NASM montou o arquivo normalmente, mas a BIOS respondeu "not a bootable disk".

O próximo passo é ler uma tecla e mostrar na tela.

**English summary:** JSystem booted and printed its own name. After three weeks of only studying C, I changed the plan: now every session builds a piece of the system. I wrote a boot sector in Assembly that prints "JSystem" with a loop, 26 bytes of code and text. I also removed the 55 AA signature on purpose, and the BIOS refused to boot from the disk. Next step: reading a key from the keyboard.

## 24/11/2026, dia 1

Hoje comecei o JSystem. Ainda não tem nada de sistema operacional, foi tudo preparação.

Instalei o NASM, o Clang e o QEMU. Os três instalaram certinho, mas o terminal não achava nenhum deles. Descobri que precisava colocar as pastas no PATH, que é a lista de lugares onde o Windows procura os programas. Depois disso funcionou.

Também aprendi o básico do PowerShell e do Git, e escrevi meu primeiro script, o build.ps1. Na primeira vez o Windows bloqueou, porque vem configurado para não rodar scripts, e tive que liberar. Por enquanto ele só mostra a versão das ferramentas e liga o QEMU.

A tela que aparece é a BIOS procurando algo para iniciar e não achando nada. Foi legal ver isso, porque é ali que um dia vai entrar o bootloader que vou escrever.

A próxima etapa é aprender C direito.

English summary: First day of JSystem. I installed NASM, Clang and QEMU, learned some PowerShell and Git basics, and wrote a small build script that starts an empty virtual machine in QEMU. Next step: learning C properly.
