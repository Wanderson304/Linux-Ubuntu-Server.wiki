**Comandos do dia a dia**

Obs:<br>

- As palavras entre colchetes devem ser substituídas pelas informações do seu sistema.<br>
- Os colchetes não fazem parte do código.<br>
- Os -- (Os traços iniciais não fazem parte do código)<br>

**Instalar um aplicativo ou pacote**<br>
-- sudo apt-get install [Nome do software]

**Remover um aplicativo ou pacote**<br>
-- sudo apt-get remove [Nome do software]<br>

**Cancelar qualquer ação que está sendo executada no terminal**<br>
-- Ctrl + C

**Limpar a tela do terminal**<br>
-- Ctrl + L

**Verificar atualização do sistema**<br>
-- sudo apt-get update 

**Instalar instalar atualizações do sistema**<br>
-- sudo apt-get upgrade 

**REALIZAR MANUTENÇÃO DO SISTEMA**<br>

- **Remover programas que estão obsoletos**<br>
-- sudo apt-get autoremove<br>

- **Limpar o cache do apt-get**<br>
-- sudo apt-get autoclean

- **Reparar pacotes quebrados**<br>
-- sudo apt-get install -f

**NAVEGAÇÃO PELO SYSTEMA**

**Ver o diretória atula**<br>
-- pwd 

**Voltar ao diretório Raiz**<br>
-- dc /

**Voltar para o diretório padrão do usuário**<br>
-- cd + em seguida aperte Enter.

**Exibir a estrutura de diretório**<br>
-- ls

**Exibir o calendário na tela**<br>
-- date;cal

**Desligar o linux**<br>

- **Desliga após alguns segundos**<br>
-- halt 

- **Deligar na hora**<br>
-- shutdown -h now

- **Desligar após 1 minuto**<br>
-- shutdown -h 1 

**Reiniciar o linux imediatamente**<br>
-- reboot

**NAVEGAR ENTRE DIRETÓRIOS**

- **Criar um diretório**<br>
-- mkdir [nome do diretório]

- **Remover um diretório**<br>
-- rm -r [nome do diretório]

- **Remover um diretório com brutalidade**<br>
-- rm -rf [nome do diretório]

- **Remover um arquivo**<br>
-- rm [nome do arquivo]

- **Exibir o histórico dos ultimos 1000 comandos digitados**<br>
-- history

- **Exibir os tipos de arquivos, se arquivo, se pasta se link**<br>
-- ls -l

**Dica**<br>

Começa com - É arquivo<br>
Começa com d É diretório<br>
Começa com l É um link<br>

**MANIPULANDO ARQUIVOS**

- **Exibir as característica de um arquivo ou documento**<br>
-- ls -l [Nome do arquivo]

- **Visualizar conteudo do arquivo**<br>
-- cat [Nome do arquivo]

- **Visualizar contrúdo do arquivo em modo descrescente**<br>
-- tac [Nome do arquivo]

- **Renomear arquivo**<br>
-- mv [nome do aquivo atual] [Novo nome do arquivo]<br>


- **Copiar arquivo**<br>
-- cp [Nome do arquivo desejado] [Nome da cópia do arquivo]<br>

**GERENCIAMENTO DE CARREGAMENTO Linux**

- **Gerenciar o carregamento do Linux**<br>
-- systemd

- **Verificar o tempo de carregamento do sistema**<br>
-- systemd-analyze

- **Verificar tempo de carregamento de cada processo do sistema**<br>
-- systemd-analyze blame

- **Exibe no nome do host atual**<br>
-- hostname

- **Exibe as informações do sistema atual**<br>
--hostnamectl

**GERENCIAMENTO DOS SERVIÇOS DO Linux**

- **Exibe o status de todos os serviços do sistema**<br>
-- systemctl

- **Exibe o status de um serviço**<br>
-- systemctl status [ssh].service

- **Verificar se um serviço está iniciando junto com o servidor**<br>
-- systemctl is-enabled [ssh].service

- **Parar um serviço**<br>
-- systemctl stop [ssh].service

- **Desativar o serviço na inicialização do sistema**<br>
-- systemctl disable [ssh].service

- **Ativar o serviço na inicialização do sistema**<br>
-- systemctl enable [ssh].service


- **Reiniciar o systema**<br>
-- systemctl reboot

- **Iniciar um serviço do sistema**<br>
-- systemctl start [ssh].service

- **Ver detalhes de um serviço**<br>
-- systemctl cat [ssh].service

**CONFIGURAÇÕES DE REDES**<br>

- **Exibir configurações da placa de rede**<br>
-- lspci

- **Exibir informações dos dispositivos e endereços de redes**<br>
-- ip address ou ip addr ou ip a

- **Redefinir as configurações de IP**<br>
-- ifup enp0s3

**EDITAR ARQUIVOS DE REDES**<br>

- **Abrir arquivo interfaces**<br>
-- sudo vi /etc/network/interfaces

- **Reiniciar interface de rede**<br>
-- systemctl restart networking

- **Derrubar interface de rede**<br>
-- ifconfig [interface] down

- **Levantar interface de rede**<br>
-- ifconfig [interface] up

- **Abrir a pasta**<br>
-- cd /etc/network

- **Exibir os arquivos dentro da pasta network**<br>
-- ls

- **Realizar backup do arquivo de rede interfaces**<br>
-- cp interfaces interfaces.bkp

- **Abrir o arquivo interface**<br>
-- vi interfaces

- **Configurar o DNS**<br>

- **Abrir o arquivo resolv.conf**<br>
-- vi /etc/resolv.conf

**USUARIOS**

- **Trocar usuário do terminal**<br>
-- su [nome_do_usuario] (Logo abaixo digitar a senha)<br>










