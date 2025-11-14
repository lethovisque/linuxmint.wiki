# Oque é Ubuntu Desktop 24.04 e para que serve?

Ubuntu Desktop 24.04 é a versão mais recente do Ubuntu para computadores pessoais, lançada em 2024.
Ele é um sistema operacional Linux gratuito, fácil de usar e focado em estabilidade e segurança.

Para que serve

Usar no dia a dia: navegar na internet, estudar, trabalhar, assistir vídeos, ouvir música.

Produtividade: já vem com pacote Office (LibreOffice), loja de aplicativos, suporte a impressoras e atualizações automáticas.

Desenvolvimento: muito usado por programadores por ser leve, seguro e ter suporte a ferramentas como Python, Node, Docker, etc.

Segurança e estabilidade: ideal para quem quer um sistema rápido, sem vírus e que não trava.

LTS (Long Term Support): a versão 24.04 recebe atualizações e correções por 5 anos, garantindo longevidade.

Em resumo - o Ubuntu Desktop 24.04 é um sistema operacional moderno, gratuito, estável e seguro para uso geral e profissional no computador.

# O que é Manjaro Desktop 24.04 para que serve e como instalar

Manjaro Desktop 25.10 é uma versão recente do Manjaro, um sistema operacional baseado no Arch Linux, porém muito mais fácil de instalar e usar.

O que é

Um sistema operacional Linux rápido, moderno e voltado para usuários que querem desempenho e controle.

Usa o gerenciador de pacotes Pacman, com acesso ao repositório Arch e ao AUR (repositório comunitário com milhares de apps).

Para que serve

Uso diário: navegar, estudar, trabalhar, jogos e multimídia.

Personalização total: KDE, GNOME ou XFCE, todos bem otimizados.

Desenvolvimento: ótimo para programadores, com acesso rápido às versões mais novas de softwares.

Desempenho: ideal para quem quer um sistema rápido e atualizado com frequência.

Como usar

Instalar: baixe a ISO, coloque em um pendrive e siga o instalador gráfico Calamares (bem simples).

Atualizar: use a ferramenta gráfica do Manjaro ou o comando sudo pacman -Syu.

Instalar programas:

Pela loja de apps (Pamac)

Ou pelo terminal: sudo pacman -S nome_do_pacote

Personalizar: ajuste tema, atalhos e aparência do desktop.

Manter o sistema: só atualizar regularmente — Manjaro é rolling release (sempre recebe novas versões).

Resumo
Manjaro Desktop 25.10 é um Linux rápido, moderno e personalizável, ideal para quem quer desempenho e versões atualizadas de programas. Fácil de instalar, usar e manter.

 - Como instalar o Manjaro no VirtualBox
1. Baixe o Manjaro

Vá ao site oficial do Manjaro (manjaro.org) e baixe a ISO da versão que você quiser (XFCE, KDE ou GNOME).

2. Crie uma máquina virtual no VirtualBox

Abra o VirtualBox.

Clique em "Novo".

Coloque:

Nome: Manjaro

Tipo: Linux

Versão: Arch Linux (64-bit)

Clique em Próximo.

3. Configure memória (RAM)

Escolha 4096 MB (4GB) se puder.

Mínimo recomendado: 2 GB.

4. Crie o disco virtual

Tipo: VDI

Alocação: Dinâmica

Tamanho: 30 GB ou mais

5. Configurar antes de iniciar

Selecione a VM → Configurações:

Sistema

Ordem de boot: Optical → Hard Disk

Desmarque Floppy

Processador

Deixe 2 núcleos (se possível)

Display (Vídeo)

Memória de vídeo: 128 MB

Ativar aceleração 3D (opcional)

Armazenamento

Clique em "Vazio"

Clique no ícone de disco → Escolher arquivo de disco → selecione a ISO do Manjaro

6. Iniciar a instalação

Clique em Iniciar.

Na tela do Manjaro, escolha Boot with open-source drivers.

Quando o desktop carregar, clique em "Install Manjaro".

7. Instalação do sistema (Calamares)

Siga as telas:

Idioma

Localização

Teclado

Particionamento → escolha Erase disk (limpar disco → só afeta a VM, não o PC real)

Nome do usuário e senha

Instalar

Aguarde finalizar e clique em Restart.

8. Remover ISO (importante)

Depois de reiniciar:

Vá em Configurações → Armazenamento

Selecione a ISO e clique em Remover disco virtual

Requisitos Mínimos

Funciona, mas não é o ideal.

CPU: 1 núcleo de 1 GHz

RAM: 1 GB (XFCE) / 2 GB (KDE ou GNOME)

Armazenamento: 30 GB livres

Placa de vídeo: qualquer integrada (Intel/AMD/NVIDIA)

Tela: 1024×768

Requisitos Recomendados (para rodar bem)

Para ter uma experiência fluida e rápida:

CPU: 2 ou mais núcleos (Intel i3/i5, AMD Ryzen, etc.)

RAM:

4 GB → XFCE

8 GB → KDE ou GNOME

Armazenamento:

SSD de 60 GB ou mais (muito mais rápido)

Placa de vídeo:

Intel ou AMD integrada já serve

NVIDIA também funciona (pode precisar de driver proprietários)

🎮 Para jogos ou uso pesado

Se você quer jogar ou programar pesado:

CPU: 4 núcleos (i5, Ryzen 5 ou melhor)

RAM: 8–16 GB

GPU: NVIDIA GTX/RTX ou AMD Radeon

SSD: 120 GB pra cima

💬 Resumo rápido:

Roda em quase qualquer PC, até fracos.

Para usar confortável: 4 GB RAM + SSD já basta.

Para KDE e GNOME, 8 GB RAM deixa muito mais suave.

---

# Documentação

instalei as ISO's do Ubunto 24.04 e o Manjaro 25.10

tentei começar baixando o Ubunto no virtual box, porém estava dando erro e não conseguimos baixar,

primeiro no Manjaro baixei o brave usando os comandos no terminal:

**sudo pacman -S brave-browser**

depois em segundo, baixei o chrome usando outro comando:

**pamac build google-chrome**

e por fim baixei o visual code usando mais um comando:

**pamac build visual-studio-code-bin**