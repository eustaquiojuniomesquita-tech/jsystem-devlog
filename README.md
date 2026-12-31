# jsystem-devlog

## 31/12/2026, dia 10

O meu kernel lê o teclado. Fechei o ano digitando nele.

![QEMU com o relógio e uma frase digitada no JSystem](images/2026-12-31-keyboard.png)

A noite começou pela porta serial, que manda mensagens do kernel para o terminal do Windows. Com ela eu consigo saber até onde o sistema chegou, mesmo se a tela ficar preta.

Depois quebrei o kernel de propósito. Coloquei a instrução `ud2`, que existe só para ser inválida, e o PC virtual reiniciou sozinho. O processador tentou avisar do erro, não achou ninguém para atender e desistiu.

Para resolver isso existe a IDT, uma tabela que diz qual função chamar em cada erro. A minha já trata três: divisão por zero, instrução inválida e page fault, que é quando o kernel mexe num endereço de memória que não está no mapa dele. Quando um deles acontece, aparece esta tela:

![Tela de erro vermelha do JSystem](images/2026-12-31-error-screen.png)

Na primeira versão o título ficava piscando. Nesse modo de tela, algumas cores de fundo fazem a letra piscar, e a que estava no código era uma delas.

A mesma tabela serve para o relógio e o teclado. Um chip interrompe o processador 100 vezes por segundo, e com isso o kernel conta há quanto tempo está ligado. O teclado também interrompe a cada tecla, mas manda só o número dela. Quem descobre a letra é uma tabela no meu código.

No caminho o kernel quase encheu os 4 KB que o boot carregava do disco. Aumentei para 16 KB.

Por enquanto só saem letras minúsculas. O próximo passo são as maiúsculas, e depois vem a memória: descobrir quanta RAM o computador tem.

**English summary:** My kernel can read the keyboard now. I also added serial port messages, a red error screen for three kinds of CPU errors, and a clock that counts the seconds since the system started. To test the errors, I broke the kernel on purpose with an invalid instruction. Before the error screen existed, the virtual machine just restarted without saying anything. Next steps: uppercase letters, then finding out how much RAM the computer has.

## 24/12/2026, dia 9

O JSystem tem um kernel. Ele é escrito em C, roda em 64 bits e me deu oi na véspera de Natal.

Comecei pelo teclado. Cada tecla que eu aperto aparece na tela, o Enter abre uma linha nova com `JSystem> ` e o Backspace apaga. Na primeira versão ele apagava até o nome do sistema. Agora o código conta quantas letras eu digitei e para quando chega em zero.

Isso já não ia caber por muito tempo nos 512 bytes, então dividi em dois arquivos. O `boot.asm` só lê o resto do disco e passa a vez para o `terminal.asm`. Quando testei, apareceu um "E" na tela. Achei que era normal, mas era o aviso de erro de leitura que eu tinha acabado de escrever: o `build.ps1` estava ligando o QEMU com o arquivo errado, que só tinha o setor de boot.

A tecla Esc sai do terminal e leva o processador de 16 para 32 bits, e depois para 64. Dali em diante não dá mais para pedir à BIOS que escreva na tela. Tenho que colocar cada letra direto na memória de vídeo, que começa no endereço `0xb8000`.

Foi nesse endereço que o kernel me pegou. Ele compilou, ligou e não mostrou nada. Eu tinha escrito `0xb800`, com um zero a menos. Coloquei o zero e apareceu em verde:

`Hello from JSystem!`

O próximo passo é a porta serial, para o kernel mandar mensagens para o terminal do Windows.

**English summary:** JSystem now has a kernel written in C, running in 64-bit mode. It also has a small terminal that reads the keyboard, with Enter and Backspace working. The boot sector loads the rest from disk, and the Esc key takes the CPU from 16 to 32 and then 64 bits. The kernel showed nothing at first because I typed the video memory address with a zero missing. Next step: the serial port, so the kernel can send messages to the Windows terminal.

## 22/12/2026, dia 8

O JSystem ligou e escreveu o próprio nome na tela.

![QEMU com a palavra JSystem na tela](images/2026-12-22-jsystem.jpg)

Entre o dia 1 e hoje eu só estudei C. Fiz 13 programinhas em três semanas e fui ficando com preguiça das sessões, porque o sistema não andava. No dia 17 mudei o plano: agora toda sessão constrói alguma coisa do JSystem, e eu aprendo a teoria quando preciso dela.

Hoje faltou luz e só comecei às 21h17.

Quando o PC liga, a BIOS lê os primeiros 512 bytes do disco e olha se os dois últimos são 55 AA. Se forem, ela pula para o código que está ali. É esse pedaço que eu escrevi, em Assembly.

Primeiro apareceu só um J. Depois tentei colocar "JS" de uma vez e não deu, porque o registrador que eu estava usando (o `al`) guarda uma letra só. Resolvi repetindo as duas linhas que escrevem na tela. Para o nome inteiro fiz um laço: ele pega uma letra, escreve, passa para a próxima e para quando encontra um zero. Código e texto deram 26 bytes, e o resto dos 512 é quase tudo zero.

![QEMU com a letra J na tela](images/2026-12-22-first-letter.jpg)

Também tirei o 55 AA de propósito. O NASM montou o arquivo normalmente, mas a BIOS respondeu "not a bootable disk".

![A BIOS respondendo not a bootable disk](images/2026-12-22-not-bootable.jpg)

O próximo passo é ler uma tecla e mostrar na tela.

**English summary:** JSystem booted and printed its own name. After three weeks of only studying C, I changed the plan: now every session builds a piece of the system. I wrote a boot sector in Assembly that prints "JSystem" with a loop, 26 bytes of code and text. I also removed the 55 AA signature on purpose, and the BIOS refused to boot from the disk. Next step: reading a key from the keyboard.

## 24/11/2026, dia 1

Hoje comecei o JSystem. Ainda não tem nada de sistema operacional, foi tudo preparação.

Instalei o NASM, o Clang e o QEMU. Os três instalaram certinho, mas o terminal não achava nenhum deles. Descobri que precisava colocar as pastas no PATH, que é a lista de lugares onde o Windows procura os programas. Depois disso funcionou.

Também aprendi o básico do PowerShell e do Git, e escrevi meu primeiro script, o build.ps1. Na primeira vez o Windows bloqueou, porque vem configurado para não rodar scripts, e tive que liberar. Por enquanto ele só mostra a versão das ferramentas e liga o QEMU.

A tela que aparece é a BIOS procurando algo para iniciar e não achando nada. Foi legal ver isso, porque é ali que um dia vai entrar o bootloader que vou escrever.

A próxima etapa é aprender C direito.

English summary: First day of JSystem. I installed NASM, Clang and QEMU, learned some PowerShell and Git basics, and wrote a small build script that starts an empty virtual machine in QEMU. Next step: learning C properly.
