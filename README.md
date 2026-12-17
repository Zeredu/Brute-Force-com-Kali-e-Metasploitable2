# Brute Force com Medusa no Kali Linux e Metasploitable 2

Projeto prático do bootcamp **Santander - Cibersegurança do Zero à Prática**, da DIO.

A proposta foi montar um laboratório fechado com duas máquinas virtuais e usar o Medusa para testar ataques de senha em três serviços diferentes: FTP, um formulário web (DVWA) e SMB. Tudo rodou em rede isolada, apenas para estudo.

Vale deixar registrado logo de cara: nada disso foi feito contra sistema de terceiros. Testar força bruta em algo que não é seu, sem autorização, é crime aqui no Brasil (Lei 12.737/2012). O Metasploitable 2 existe exatamente para servir de alvo nesse tipo de exercício, então é o ambiente certo para praticar.

## Ambiente

Subi duas VMs no VirtualBox:

- **Kali Linux** — a máquina atacante, de onde saíram todos os comandos (Medusa, Nmap, enum4linux, smbclient).
- **Metasploitable 2** — o alvo, um Linux vulnerável de propósito.

As duas ficaram numa rede **Host-Only** (`vboxnet0`), sem saída para a internet. Assim o tráfego não escapa do laboratório e não corro risco de atingir nada fora dele. Durante os testes o alvo respondeu no IP `192.168.56.101`.

## Reconhecimento

Antes de atacar, o primeiro passo é ver o que o alvo tem exposto. Rodei um scan de versão nas portas que interessavam para o projeto:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

As portas usadas aqui foram:

- **21 (FTP)** — alvo do brute force
- **80 (HTTP)** — onde roda o DVWA
- **139 e 445 (SMB)** — usadas na enumeração e no password spraying

## Criação das wordlists

Montei duas listas simples, uma de usuários e outra de senhas comuns:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

Não precisei de nada enorme como a rockyou para este exercício. A ideia é demonstrar o conceito, e como o Metasploitable usa credenciais fracas (o clássico `msfadmin:msfadmin`), listas curtas já são suficientes para encontrar a combinação. As duas listas estão na pasta [`wordlists`](./wordlists).

## Ataque ao FTP (força bruta)

Força bruta é testar várias senhas para cada usuário até cair em uma combinação válida. No FTP o comando ficou assim:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

O que cada parte faz:

- `-h` → o alvo
- `-U` e `-P` → as listas de usuário e de senha
- `-M ftp` → o módulo do serviço
- `-t 6` → tentativas em paralelo

Anotações completas em [`docs/Ataque_FTP.txt`](./docs/Ataque_FTP.txt).

## Ataque ao formulário web (DVWA)

O alvo aqui foi a tela de login do DVWA, acessível em `192.168.56.101/dvwa/login.php`. A diferença para o FTP é que o Medusa precisa entender como o formulário é montado para conseguir automatizar o envio das tentativas:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL:Login failed' -t 6
```

Os marcadores `^USER^` e `^PASS^` são os pontos onde o Medusa encaixa cada combinação das listas. Já o `FAIL:Login failed` é o texto que a página devolve quando o login dá errado — é assim que a ferramenta distingue uma tentativa que falhou de uma que deu certo.

Anotações completas em [`docs/Ataque_WEB.txt`](./docs/Ataque_WEB.txt).

## Ataque ao SMB (enumeração e password spraying)

No SMB mudei a abordagem. Primeiro enumerei o que o serviço deixava ver — usuários, grupos e compartilhamentos — com o enum4linux, salvando toda a saída em um arquivo para analisar com calma depois:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
less enum4_output.txt
```

O `-a` faz a enumeração completa e o `| tee enum4_output.txt` grava o resultado em arquivo sem deixar de mostrar na tela.

Com os usuários em mãos, em vez de brute force apliquei **password spraying**. A diferença importa: no brute force você joga muitas senhas em um usuário só e corre o risco de travar a conta; no spraying você testa uma única senha contra vários usuários. É mais discreto e evita o bloqueio por excesso de tentativas.

```bash
medusa -h 192.168.56.101 -U users.txt -p msfadmin -M smbnt -t 6
```

Aqui vale reparar em dois detalhes: o `-p` é minúsculo (uma senha só, não uma lista) e o módulo é o `smbnt`, que é o do Medusa para SMB.

Depois de encontrar uma combinação válida, confirmei o acesso de fato usando o smbclient:

```bash
# listar os compartilhamentos
smbclient -L //192.168.56.101/ -U msfadmin

# acessar um compartilhamento
smbclient //192.168.56.101/tmp -U msfadmin
```

Anotações completas em [`docs/Ataque_SMB.txt`](./docs/Ataque_SMB.txt).

## Brute force x password spraying

Como é fácil confundir os dois, vale o resumo:

- **Brute force** — muitas senhas para um usuário. Usa `-P` (lista de senhas). É mais barulhento e pode travar a conta.
- **Password spraying** — uma senha para muitos usuários. Usa `-p` (senha única). É mais discreto e foge das políticas de bloqueio.

## Como se proteger

Olhando para o que funcionou nos testes, as defesas que resolveriam a maior parte do problema:

- **Senha forte e única.** Boa parte do que deu certo aqui só foi possível por causa de credencial fraca (`msfadmin`, `123456`).
- **Bloqueio de conta** após um número de tentativas erradas, o que inviabiliza o brute force.
- **Autenticação em dois fatores (MFA).** Mesmo que a senha vaze, sozinha ela não entra.
- **Desativar serviços que não são usados**, reduzindo a superfície de ataque.
- **Fail2ban ou limite de tentativas por IP** para barrar quem fica insistindo.
- **Logs e monitoramento** para perceber tentativas de login fora do normal.
- **Atualizar protocolos antigos**: trocar FTP por SFTP/FTPS e desativar o SMBv1.

## Organização do repositório

```
├── README.md          documentação do projeto
├── docs/              anotações de cada ataque (FTP, WEB, SMB)
├── wordlists/         users.txt e pass.txt
└── images/            prints do laboratório
```

## Ferramentas utilizadas

Kali Linux, Metasploitable 2, VirtualBox, Medusa, Nmap, enum4linux, smbclient e DVWA.

---

Repositório feito por [Zeredu](https://github.com/Zeredu) como parte do desafio do bootcamp Santander - Cibersegurança do Zero à Prática, da [DIO](https://www.dio.me/).
