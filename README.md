# desafio-seguranca-medusa
Laboratório de auditoria de segurança com Kali Linux, Medusa e ambientes vulneráveis.
  Após a instalação das MVs Kali Linux e Matesplotable.2, é necessário ajustá-las para uma rede interna onde elas se comuniquem entre si. Para isso, na tela inicial do VirtualBox, selecione uma das máquinas, clique em Configurações, depois em Rede e, na seção Adaptador, onde diz "Ligado a", selecione Placa de rede exclusiva de hospedeiro (Host-only).

VirtualBox > Máquina Virtual > Configurações > Rede > Adaptador > Ligado a > Host Only

IMG: KALIHOST E IMG:MATESPLOTABLEHOST

Depois, repita o processo com a outra máquina, garantindo que ambas estejam conectadas uma à outra.

A máquina Matesplotable será nossa máquina-alvo, então nela digitamos o comando ifconfig para extrairmos seu IP

IMG:IPms

Com esta informação, conferimos se as máquinas estão se comunicando entre si no terminal Kali Linux com o comando:

ping -c 3 IP_DO_MATESPLOTABLE

Se retornar os 3 pacotes sem erro, confirmamos a conexão entre as máquinas.

IMG: IP_ping_kali

## Execução de ataque Brute Force em FTP ##

1ª Etapa é a enumeração, para ver quais serviços estão disponíveis no sistema-alvo

no terminal kali utilizar o comando:

nmap -sV -p 21,22,80,445,139 IP-DO-MATESPLOTABLE

Este comando irá escanear as portas 21,22,80,445 e 139 do alvo, que são portas muito comuns de serviços FTP,SSH,HTTP e SMB.

IMG:PRINT05

Com isso podemos ver quais portas estão abertas e suas respectivas versões.

Para confirmar que o nosse serviço FTP está realmente ativo, vamos tentar acessá-lo diretamente pelo terminal:

ftp IP_DO_MATESPLOTABLE

Se retornar uma solicitação de login e senha confirma nossa conexão, porém não sabemos o login e a senha, ainda.

IMG: Print06

Para tentar descobrir o login e a senha, utilizaremos o ataque de força bruta com a ferramenta Medusa do kali Linux.

Primeiramente precisaremos criar duas listas, uma com possíveis nomes de usuários e outra com possíveis senhas de acesso.

echo -e "user\nmsfadmin\nadmin\nroot" > users.txt

echo -e "12345\npassword\nqwerty\nmsfadmin" > pass.txt

Agora com as listas criadas, iremos realizar nosso ataque utilizando o Medusa

medusa -h IP_DO_MATESPLOTABLE -U users.txt -P pass.txt -M ftp -t 6

IMG: Print07

Note que conseguimos ver uma combinação com a descrição "SUCCESS", demonstrando o sucesso do ataque.

Agora podemos testa novamente o comando ftp

ftp IP_DO_MATESPLOTABLE

E preenches com o login e senha descobertos:

IMG: Print08

###Ataque Brute Force com Medusa bem sucedido!! ###

###Ataque com Simulação de tentativas em formulário web(DVWA) ###

Agora, vamos tentar automatizar um sistema de tentativas de login e senha em um formulário de login, explorando quaisquer vulnerabilidades encontradas.

1º Passo: No navegador buscar por:

IP_DO_MATESPLOTABLE/dvwa/login.php

IMG: print001

Agora, acessamos a barra do desenvolvedor que pode ser acessada com diferentes comandos dependendo da máquina. No meu caso:

Ctrl+shift+i

Agora, após clicar na aba Network tenta-se realizar um login com valores quaisquer, buscando o erro.

Na barra de desenvolvedor acessar: POST>Request ;Descobrindo agora os parametros utilizados no site em questão.

IMG: Print002

Também nota-se que a resposta para o login incorreto é : 'Login Failed', que será utilizado como parametro de erro para o Medusa posteriormente.

# Automação#

Primeiramente criaremos duas listas, umas com nome de usuários possíveis e outra com as senhas possíveis, chamados de wordlists.Utilizando os comandos:

echo -e "user\nmsfadmin\nadmin\nroot" > users.txt

echo -e "12345\npassword\nqwerty\nmsfadmin" > pass.txt

Agora o comando medusa para a simulação de logins:

medusa -h IP_DO_MATESPLOTABLE -U users.txt -P pass.txt -M http \ -m PAGE:'/dvwa/login.php' \ -m FORM: 'username=^USER^&password=^PASS^&Login=Login' \ -m 'FAIL=Login failed' -t 6

IMG: Print003

Note que após várias tentativas falhas, o medusa retornou também uma lista com várias possibilidades de logins com sucesso, que podemos utilizar para logar no formulário do site em questão.

Obs: Caso o login não funcione, repita o comando Medusa que ela gerará uma nova lista de opções de login.

IMG:Print004

###Ataque bem sucedido###

###Ataque password spraying em SMB###

Nesse modo estaremos testando senhas comuns para diferentes usuários, evitando sermos descobertos por tentativas excessivas de login.

Primeira Etapa: Enumeração de usuários

enum4linux -a 192.168.56.101 | tee enum4_output.txt

img: print005

Isso nos trás várias informações, com o comando:

less enum4output.txt

podemos navegar entre as informações

img: print006

Podemos encontrar uma lista com vários nomes de usuários.

# Agora vamos criar uma wordlist com os nomes dos usuários:

echo -e "user\nmsfadmin\nservice" > smb_users.txt

#Criar a word list de senhas com password-spraying

echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt

#Ataque com Medusa

medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50

IMG: print007

Note que após algumas tentativas foi possível encontrar uma combinação com acesso permitido

##Provando que o acesso é real##



smbclient -L //192.168.56.101 -U msfadmin

img: print008
