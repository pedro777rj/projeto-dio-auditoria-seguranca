Projeto DIO — Auditoria de Segurança em Laboratório

1. Objetivo

Realizar atividades práticas de reconhecimento e auditoria de segurança utilizando Kali Linux, Nmap e Medusa em ambiente virtual isolado.

2. Ambiente utilizado

Sistema de auditoria: Kali Linux 2026.3

Máquina de testes: Metasploitable 2

Virtualização: Oracle VirtualBox

Rede: Host-only

IP do Kali Linux: 192.168.56.101

IP do Metasploitable 2: 192.168.56.102

3. Etapa 1 — Reconhecimento com Nmap

Comando utilizado

nmap -sV --top-ports 100 192.168.56.102

Principais resultados

Porta

Serviço

Versão

21

FTP

vsftpd 2.3.4

22

SSH

OpenSSH 4.7p1

23

Telnet

Linux telnetd

25

SMTP

Postfix

80

HTTP

Apache 2.2.8

139/445

SMB

Samba 3.X–4.X

2121

FTP

ProFTPD 1.3.1

3306

MySQL

MySQL 5.0.51a

5432

PostgreSQL

PostgreSQL 8.3.0–8.3.7

5900

VNC

Protocolo 3.3

Resultado

O escaneamento confirmou que a máquina Metasploitable 2 estava ativa e apresentava diversos serviços acessíveis.

As portas FTP (21) e SMB (139/445) foram selecionadas para as próximas etapas do laboratório.

4. Resumo das atividades realizadas

Testes controlados de autenticação FTP com Medusa.

Enumeração de usuários e testes controlados em SMB.

Automação de tentativas de autenticação no DVWA.

Documentação de medidas de mitigação.

5. Considerações de segurança

Todas as atividades serão realizadas exclusivamente em ambiente virtual isolado, com máquinas destinadas a testes de segurança.


## 6. Etapa 2 — Preparação da auditoria FTP

### Ferramenta utilizada
- Medusa v2.3
- Módulo FTP (ftp.mod)

### Preparação da lista de teste
Foi criada uma lista chamada`ftp-senhas.txt`, contendo cinco senhas fictícias para uso exclusivo no laboratório.

### Objetivo
Demonstrar a importância de utilizar senhas fortes e implementar mecanismos de proteção contra tentativas repetidas de autenticação.

### Próxima atividade
Realizar a validação controlada do serviço FTP e documentar os resultados.

## 7. Etapa 3 — Validação manual do FTP

### Conexão com o servidor

Foi estabelecida uma conexão FTP entre o Kali Linux e o Metasploitable 2.

### Autenticação

Foi realizado um teste manual utilizando as credenciais do laboratório:

- Usuário: msfadmin
- Senha: msfadmin

Resultado: autenticação realizada com sucesso (230 Login successful).

### Listagem de diretórios

Foi executado o comando `ls`, que identificou o diretório `vulnerable` no servidor FTP.

### Encerramento da conexão

A conexão foi encerrada corretamente utilizando o comando `bye`.

### Análise de segurança

O teste demonstrou que credenciais simples e previsíveis podem permitir acesso indevido a serviços FTP.

### Medidas de mitigação
- Utilizar senhas fortes e exclusivas.
- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Restringir o acesso ao serviço por firewall.
- Monitorar tentativas de autenticação.

## 8. Etapa 4 — Auditoria automatizada FTP com Medusa

### Objetivo

Realizar uma auditoria controlada de autenticação no serviço FTP do Metasploitable 2.

### Resultado do teste

O Medusa realizou tentativas utilizando cinco senhas de teste para o usuário `msfadmin`.

Foi identificada uma credencial válida:

- Usuário: `msfadmin`
- Senha: `msfadmin`
- Resultado: autenticação encontrada com sucesso (`ACCOUNT FOUND`).

### Análise de segurança

O resultado demonstrou que uma senha simples e previsível pode ser descoberta por meio de tentativas automatizadas de autenticação.

### Medidas de mitigação

- Exigir senhas fortes e exclusivas.
- Implementar limitação de tentativas de autenticação.
- Monitorar e registrar tentativas de acesso.
- Desabilitar serviços FTP sem criptografia e priorizar SFTP ou FTPS.
- Aplicar políticas de bloqueio e alertas de segurança.


## 9. Etapa 5 — Enumeração SMB com enum4linux

### Objetivo

Identificar informações disponíveis no serviço SMB do Metasploitable 2, incluindo usuários, grupo de trabalho e compartilhamentos.

### Ferramentas utilizadas

- Nmap 7.99
- enum4linux v0.9.1

### Portas identificadas

- Porta 139: SMB/NetBIOS.
- Porta 445: SMB.

### Informações do servidor

- Nome: `METASPLOITABLE`
- Grupo de trabalho: `WORKGROUP`
- Serviço: Samba 3.0.20-Debian.

### Usuários identificados

A enumeração identificou 34 contas de usuário, incluindo:

- `root`
- `user`
- `msfadmin`
- `postgres`
- `www-data`
- `ftp`
- `backup`

### Compartilhamentos identificados

Foram encontrados cinco compartilhamentos:

- `print$`
- `tmp`
- `opt`
- `IPC$`
- `ADMIN$`

O compartilhamento `tmp` permitiu conexão e listagem. Os compartilhamentos `print$`, `opt` e `ADMIN$` apresentaram acesso negado.

### Análise de segurança

A enumeração demonstrou que o servidor disponibiliza informações sobre contas e compartilhamentos mesmo sem autenticação explícita.

O acesso ao compartilhamento `tmp` merece atenção, pois pode permitir a exposição de informações armazenadas no servidor.


### Medidas de mitigação

- Restringir a enumeração anônima de usuários.
- Exigir autenticação para acessar compartilhamentos.
- Aplicar permissões mínimas necessárias.
- Revisar compartilhamentos públicos e temporários.
- Atualizar versões antigas do Samba.
- Monitorar acessos e atividades nos compartilhamentos

## 10. Etapa 6 — Validação manual da autenticação SMB

### Objetivo

Verificar se a conta identificada durante a enumeração SMB permite autenticação no servidor Metasploitable 2.

### Ferramenta utilizada

- smbclient

### Procedimento

Foi executado o comando:

`smbclient -L //192.168.56.102 -U msfadmin`

A autenticação foi realizada com sucesso utilizando a conta de teste do laboratório.

### Resultado

O servidor apresentou os compartilhamentos disponíveis, incluindo o diretório pessoal `msfadmin`, e identificou o grupo de trabalho `WORKGROUP`.

### Evidência

- Arquivo: `smb-validacao.txt`

### Análise de segurança

A validação demonstrou que uma conta com credenciais conhecidas consegue autenticar no serviço SMB.

### Medidas de mitigação

- Utilizar senhas fortes e exclusivas.
- Restringir o acesso aos compartilhamentos.
- Monitorar tentativas de autenticação.
- Revisar permissões das contas e diretórios compartilhados.

## 11. Etapa 7 — Preparação para auditoria SMB

### Objetivo

Preparar listas pequenas de usuários e senhas para uma demonstração controlada de autenticação SMB no ambiente Metasploitable 2.

### Arquivos preparados

- `smb-usuarios.txt`: contém os usuários `msfadmin` e `user`.
- `smb-senhas.txt`: contém uma senha de teste.

### Ferramentas utilizadas

- Medusa
- SMB
- Kali Linux

### Considerações de segurança

Os testes são realizados exclusivamente no laboratório isolado, utilizando contas e credenciais de teste.

A utilização de listas pequenas reduz as tentativas desnecessárias de autenticação.

## 12. Etapa 8 — Password Spraying SMB com Medusa

### Objetivo

Demonstrar uma tentativa controlada de password spraying no serviço SMB do Metasploitable 2.

### Ferramentas utilizadas

- Kali Linux
- Medusa v2.3
- Serviço SMB (porta 445)

### Arquivos utilizados

- `smb-usuarios.txt`
- `smb-senhas.txt`

### Comando executado

`medusa -h 192.168.56.102 -U smb-usuarios.txt -P smb-senhas.txt -M smbnt -n 445 -O smb-medusa-resultado.txt`

### Resultado

O Medusa identificou uma autenticação válida:

- Usuário: `msfadmin`
- Senha: `msfadmin`
- Resultado: `SUCCESS (ADMIN$ - Access Allowed)`.

A conta `user` também foi verificada, mas não houve registro de autenticação bem-sucedida para ela.

### Análise de segurança

O teste demonstrou que uma senha fraca e previsível pode permitir acesso a recursos SMB.

### Medidas de mitigação

- Exigir senhas fortes e exclusivas.
- Implementar políticas contra reutilização de senhas.
- Monitorar tentativas de autenticação.
- Restringir o acesso aos compartilhamentos administrativos.
- Aplicar bloqueios e alertas para tentativas suspeitas.

## 13. Etapa 9 — Validação manual do formulário DVWA

### Objetivo

Verificar manualmente a autenticação no formulário Brute Force do DVWA.

### Configuração

- Aplicação: DVWA
- Nível de segurança: Low
- Usuário: admin
- Senha: password

### Resultado

A autenticação foi realizada com sucesso. A aplicação exibiu a mensagem:

`Welcome to the password protected area admin`

### Análise de segurança

A validação confirmou que as credenciais utilizadas permitem acesso à área protegida do DVWA.

### 13.1 Identificação dos campos do formulário

Por meio do Inspector do Firefox, foram identificados os seguintes campos:

- Campo de usuário: `username`
- Campo de senha: `password`

A aplicação utiliza sessão PHP e controle de nível de segurança.

### 13.2 Análise da requisição HTTP

Por meio da aba Network do Firefox, foi identificado que o formulário Brute Force utiliza o método GET.

Os parâmetros observados foram:

- username
- password
- Login

A requisição retornou HTTP 200 OK.

### 13.3 Evidência da requisição HTTP

A captura de tela `dvwa-evidencia-get-200.png` foi armazenada na pasta do projeto.

A imagem demonstra a requisição GET e a resposta HTTP 200 OK observadas no Firefox Developer Tools.

### Análise de segurança

O envio de credenciais por GET expõe os parâmetros na URL, podendo deixá-los registrados no histórico do navegador e em logs do servidor.

### 13.4 Validação da sessão autenticada

Foi realizada uma nova requisição HTTP utilizando a sessão autenticada do DVWA.

### Resultado

A aplicação retornou novamente a mensagem:

`Welcome to the password protected area admin`

O resultado confirmou que a sessão PHP estava válida e permitia realizar a autenticação no formulário Brute Force.

### Evidências

- `dvwa-evidencia-get-200.png`
- `dvwa-validacao.txt`

### Considerações

Os testes manuais confirmaram o funcionamento do formulário e a identificação das respostas de sucesso e falha de autenticação.

### 13.5 Auditoria automatizada com Medusa — situação

O módulo `web-form` do Medusa foi identificado e suas opções foram consultadas com `medusa -M web-form -q`.

Parâmetros identificados no formulário DVWA:

- Método HTTP: GET
- Caminho: `/dvwa/vulnerabilities/brute/`
- Campo de usuário: `username`
- Campo de senha: `password`
- Campo de envio: `Login`
- Mensagem de falha: `Username and/or password incorrect.`

A autenticação manual foi validada no ambiente de laboratório. Também foi identificada a necessidade de manter uma sessão autenticada para acessar o formulário.

**Status:** a execução automatizada com Medusa ainda não foi concluída. Portanto, não são apresentados resultados de tentativas automatizadas nesta etapa.


### 13.6 Medidas de mitigação

Para reduzir os riscos identificados durante os testes realizados no DVWA, são recomendadas as seguintes medidas de segurança:

- **Utilização de HTTPS:** proteger a comunicação entre o navegador e o servidor, evitando a exposição de credenciais durante a transmissão.
- **Utilização do método POST:** evitar o envio de credenciais pelo método GET, reduzindo sua exposição na URL, no histórico do navegador e em logs.
- **Limitação de tentativas:** implementar mecanismos para limitar a quantidade de tentativas de autenticação em determinado período.
- **Bloqueio temporário:** bloquear temporariamente contas ou acessos após várias tentativas consecutivas de autenticação inválida.
- **Senhas fortes:** exigir senhas complexas e evitar a utilização de credenciais padrão ou facilmente descobertas.
- **Proteção de sessões:** configurar cookies com os atributos `HttpOnly`, `Secure` e `SameSite`, reduzindo riscos relacionados ao roubo e uso indevido de sessões.
- **Monitoramento:** registrar e monitorar tentativas repetidas de autenticação, permitindo identificar possíveis ataques de força bruta.

A aplicação dessas medidas contribui para reduzir a exposição de credenciais e dificultar ataques automatizados de força bruta contra formulários de autenticação.
