**Storage**

[Doc ???]() <br>

[Limpando inodes, cache de disco e File System no Linux COMPARTILHE!
[VINÍCIUS VIEIRA]](https://imasters.com.br/perfil/viniciussejalivre-org) <br>
[Como adicionar espaço de swap no Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-20-04-pt) <br>

**Outros**

[No space left on device error](https://www.digitalocean.com/community/questions/28-no-space-left-on-device-error) <br>
[Investigating 'You don't have enough free space in /var/cache/apt/archives/' errors](https://www.marksayson.com/blog/investigating-space-issues-in-var-cache-apt-archives/) <br>

**Erro:** failed to register layer: Error processing tar file(exit status 1): write /usr/lib/x86_64-linux-gnu/libsmartcols.so.1.1.0: no space left on device <br>

**Solução:**

No meu cso apliquei essa solução no Ubuntu.

1º Execute o comando df -h ele vai listar informações dos inodes e do volume do Linux Ubuntu.

2º Após isso localize a linha /dev/mapper/[aqui vai estar o nome do seu disco]

3º Após desocbrir o novo do seu disco execute os comandos abaixo:

 Seu sistema de arquivos raiz está em LVM (gerenciador de volume lógico). Há uma chance de haver espaço não utilizado disponível no grupo de volumes. Pode verificar isos com o comando:

vgdisplay

Haverá uma linha Free  PE / Size, se não for zero, você poderá alocar esse espaço para o sistema de arquivos raiz. Se você deseja alocar todo o espaço disponível, use o comando:


lvresize --extents +100%FREE /dev/mapper/nome-do-seudisco

no meu caso ficou assim:

lvresize --extents +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv


Depois que o tamanho do dispositivo foi aumentado, o próprio sistema de arquivos precisa ser aumentado para usar o espaço extra. Aqui estou assumindo que o sistema de arquivos é ext4, verifique primeiro com mounte veja o tipo listado.

resize2fs /dev/mapper/nome-do-seudisco

no meu caso ficou assim:

resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv

Agora teste as ações que estava fazendoe veja se ainda recebe o erro de falta de espaço:

**Fonte:** ["No space left on device" when extracting tar archive](https://unix.stackexchange.com/questions/504658/no-space-left-on-device-when-extracting-tar-archive) <br>



