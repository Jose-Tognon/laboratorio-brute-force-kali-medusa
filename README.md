# 🔐 Laboratório de Cibersegurança: Brute Force com Kali Linux e Medusa

## 📌 Sobre o projeto

Este projeto tem como objetivo documentar a implementação de um laboratório prático de segurança da informação, utilizando Kali Linux, Metasploitable 2, DVWA e a ferramenta Medusa.

O laboratório foi desenvolvido em ambiente virtualizado, utilizando o VirtualBox, permitindo estudar técnicas de reconhecimento de rede, enumeração de serviços, identificação de vulnerabilidades e simulação de ataques de força bruta.

Os testes foram realizados exclusivamente em máquinas virtuais próprias, isoladas da rede externa, com finalidade educacional.

O foco principal foi compreender como credenciais fracas, serviços desatualizados e configurações inseguras podem comprometer a segurança de sistemas.

---

## 🎯 Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Identificar serviços e portas abertas utilizando Nmap.
- Realizar enumeração de usuários e compartilhamentos SMB.
- Utilizar Medusa para auditoria de autenticação.
- Testar mecanismos de autenticação em serviços FTP e aplicações web.
- Compreender os riscos relacionados a senhas fracas.
- Identificar possíveis falsos positivos durante testes automatizados.
- Estudar técnicas de prevenção e mitigação.

---

## 🖥️ 1. Ambiente utilizado

O laboratório foi desenvolvido utilizando duas máquinas virtuais no Oracle VirtualBox.

| Máquina | Sistema | Função |
|---|---|---|
| Atacante | Kali Linux | Execução das ferramentas de auditoria |
| Alvo | Metasploitable 2 | Sistema vulnerável para testes |
| Aplicação web | DVWA | Simulação de vulnerabilidades web |

### Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Nmap | Reconhecimento de rede e identificação de portas |
| Medusa | Auditoria automatizada de autenticação |
| Enum4linux | Enumeração de informações SMB |
| FTP | Interação com serviço de transferência de arquivos |
| VirtualBox | Virtualização do laboratório |

### Configuração de rede

Foi utilizada uma rede Host-Only no VirtualBox, permitindo a comunicação entre as máquinas virtuais sem expor diretamente os serviços vulneráveis à rede externa.

---

## 🔎 2. Reconhecimento e identificação de serviços

A primeira etapa consistiu em identificar os serviços disponíveis na máquina de destino.

Para isso, utilizei o Nmap.

```bash
nmap -sV -O IP
```

### Importância dessa etapa

A identificação de serviços é fundamental para compreender a superfície de ataque de um sistema.

Serviços desnecessários, versões antigas e configurações inadequadas podem representar riscos de segurança.

---

## 👥 3. Enumeração SMB com Enum4linux

Após identificar o serviço SMB, utilizei o Enum4linux para coletar informações disponibilizadas pelo serviço.

Comando utilizado:

```bash
enum4linux -a IP
```

O parâmetro `-a` executa uma enumeração abrangente das informações disponíveis.

Entre os dados que podem ser identificados estão:

- Informações do sistema operacional.
- Nome do grupo de trabalho.
- Informações do servidor SMB.
- Usuários disponíveis.
- Compartilhamentos de rede.
- Informações relacionadas a políticas de senha, quando expostas.

### Por que isso é importante?

A enumeração SMB pode revelar informações que auxiliam um auditor a identificar configurações inadequadas.

Por exemplo, a exposição desnecessária de nomes de usuários facilita ataques direcionados contra autenticação.

Entretanto, conseguir enumerar um usuário não significa que seja possível autenticar utilizando aquela conta.


### Medusa

```bash
medusa -h HOST -U USERS -P PASSWORDS -M MODULE
```

| Parâmetro | Função |
|---|---|
| `-h` | Host de destino |
| `-U` | Arquivo com usuários |
| `-u` | Usuário específico |
| `-P` | Arquivo com senhas |
| `-p` | Senha específica |
| `-M` | Módulo do serviço |
| `-t` | Quantidade de tarefas simultâneas |

Os testes foram direcionados exclusivamente aos serviços do laboratório.

---

## 📂 4. Auditoria do serviço FTP

Durante o laboratório, foi identificado o serviço FTP na máquina Metasploitable 2.

Uma conexão manual pode ser realizada utilizando:

```bash
ftp IP
```

Após a conexão, alguns comandos úteis são:

| Comando | Função |
|---|---|
| `ls` | Lista arquivos |
| `pwd` | Mostra o diretório atual |
| `cd` | Acessa outro diretório |
| `get` | Baixa um arquivo |
| `put` | Envia um arquivo |
| `bye` | Encerra a conexão |



### 5 Teste de autenticação HTTP com Medusa

Durante os testes na aplicação DVWA, utilizei o Medusa para automatizar tentativas de autenticação no formulário de login.

O comando utilizado foi:

```bash
medusa -h IP  -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&login=Login' \
-m 'FAIL=Login failed' -t 6
```

#### Explicação dos parâmetros

| Parâmetro | Significado |
|---|---|
| `-h IP` Define o endereço IP da máquina de destino. |
| `-U users.txt` | Informa o arquivo contendo os nomes de usuários. |
| `-P pass.txt` | Informa o arquivo contendo as senhas utilizadas nos testes. |
| `-M http` | Seleciona o módulo HTTP do Medusa. |
| `PAGE:'/dvwa/login.php'` | Define a página de autenticação que será acessada. |
| `FORM:'...'` | Define os campos enviados pelo formulário HTTP. |
| `^USER^` | Marcador substituído pelo nome de usuário de cada tentativa. |
| `^PASS^` | Marcador substituído pela senha de cada tentativa. |
| `FAIL=Login failed` | Define o texto utilizado para identificar uma resposta de falha de autenticação. |
| `-t 6` | Define até seis tarefas simultâneas. |

#### Entendendo o funcionamento

O Medusa utiliza os arquivos `users.txt` e `pass.txt` para gerar combinações de credenciais.

Os marcadores `^USER^` e `^PASS^` são substituídos automaticamente durante as tentativas.

O parâmetro `-t 6` permite executar até seis tarefas simultaneamente, aumentando a velocidade de execução em comparação com uma execução sequencial.

O parâmetro `FAIL=Login failed` é utilizado para procurar uma mensagem de falha na resposta da aplicação.

**Observação importante:** a identificação de uma tentativa bem-sucedida depende do comportamento real da aplicação. É necessário validar o resultado verificando a sessão autenticada, os cookies e o conteúdo retornado, pois uma resposta HTTP 200 isoladamente não comprova que o login foi realizado com sucesso.

---

## ⚠️ 6. Identificação de vulnerabilidades

Durante a análise dos serviços, foram estudados os seguintes riscos:

| Vulnerabilidade | Possível impacto |
|---|---|
| Senhas fracas | Acesso não autorizado |
| FTP sem criptografia | Exposição de credenciais |
| SMB mal configurado | Exposição de informações |
| Usuários facilmente enumeráveis | Facilitação de ataques direcionados |
| Serviços desatualizados | Exploração de falhas conhecidas |
| Ausência de bloqueio de tentativas | Maior exposição a força bruta |
| Ausência de MFA | Maior dependência da segurança da senha |

---

## 🛡️ 7. Medidas de prevenção e mitigação

Após compreender o funcionamento dos ataques, foram estudadas medidas que ajudam a proteger os sistemas.

### Proteção de autenticação

- Utilizar senhas longas e exclusivas.
- Implementar autenticação multifator (MFA).
- Aplicar limitação de tentativas de login.
- Implementar bloqueios temporários progressivos.
- Monitorar tentativas suspeitas.

### Proteção de serviços

- Desabilitar serviços desnecessários.
- Atualizar sistemas e aplicações.
- Restringir o acesso ao SMB.
- Utilizar SFTP em substituição ao FTP tradicional.
- Aplicar regras de firewall.
- Desabilitar compartilhamentos desnecessários.

### Monitoramento

- Registrar tentativas de autenticação.
- Identificar padrões anormais de acesso.
- Monitorar IPs com muitas tentativas.
- Criar alertas para comportamentos suspeitos.

---

## 🧠 8. Principais aprendizados

O desenvolvimento deste laboratório permitiu compreender melhor como funciona o processo de auditoria de segurança.

Os principais aprendizados foram:

1. O reconhecimento de rede é uma etapa fundamental para identificar serviços disponíveis.
2. O Nmap permite identificar portas abertas, versões de serviços e possíveis informações sobre o sistema operacional.
3. A enumeração SMB pode revelar informações importantes sobre usuários e compartilhamentos.
4. O Medusa automatiza testes de autenticação em diferentes protocolos.
5. Brute Force e Password Spraying possuem estratégias diferentes.
6. A análise de cookies, sessões e respostas HTTP é importante para validar resultados.
7. A segurança não depende apenas de senhas fortes, mas também de configurações adequadas, monitoramento e controle de acesso.

Um dos pontos mais importantes foi perceber que executar uma ferramenta não é suficiente: é necessário interpretar os resultados e compreender o comportamento do serviço analisado.

---

## 📚 9. Aviso legal

Este projeto possui finalidade exclusivamente educacional.

Todos os testes foram realizados em ambiente virtualizado e controlado, utilizando máquinas próprias e aplicações intencionalmente vulneráveis.

Não utilize técnicas de força bruta, enumeração ou exploração contra sistemas sem autorização expressa de seus responsáveis.

---

## 👨‍💻 Autor

**José Victor Martins Rodrigues Tognon**

Estudante de Engenharia da Computação | UNIVESP
