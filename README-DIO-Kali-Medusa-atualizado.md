# Laboratório de Auditoria de Autenticação — Kali Linux, Medusa e Metasploitable 2

> Projeto educacional realizado para o desafio da DIO. Os testes descritos como executados correspondem às evidências relatadas durante a prática. Os cenários sem evidência estão identificados como pendentes.

## 1\. Objetivo

Montar um laboratório isolado no VirtualBox para estudar riscos relacionados à autenticação e documentar:

* descoberta de serviços com Nmap;
* verificação de acesso anônimo em FTP;
* reconhecimento dos módulos do Medusa;
* preparação de uma wordlist de laboratório;
* análise dos cenários web (DVWA) e SMB, quando houver evidências.

## 2\. Escopo e ambiente

|Máquina|Função|Endereço informado|
|-|-|-|
|Kali Linux|Estação de auditoria|`192.168.56.102`|
|Metasploitable 2|Alvo vulnerável de laboratório|`192.168.56.101`|

Os testes devem permanecer restritos às máquinas próprias, em rede Host-only ou outra rede isolada equivalente. Não exponha o Metasploitable à internet ou à rede de produção.

## 3\. Ferramentas

* VirtualBox
* Kali Linux
* Metasploitable 2
* Nmap
* Medusa
* Cliente FTP
* DVWA (cenário previsto; execução ainda não comprovada)

## 4\. Preparação e conectividade

Foi informado que o teste de conectividade abaixo recebeu quatro respostas:

```bash
ping -c 4 192.168.56.101
```

**Resultado registrado:** 4 respostas recebidas. A comunicação IP entre as VMs estava funcionando no momento do teste.

## 5\. Resultado executado — auditoria FTP

### 5.1 Descoberta da porta

Comando executado:

```bash
nmap -Pn -p 21 192.168.56.101
```

Resultado relatado:

```text
PORT   STATE SERVICE
21/tcp open  ftp
```

**Interpretação:** a porta TCP 21 estava aberta no alvo.

### 5.2 Identificação do serviço

Comando executado:

```bash
sudo nmap -n -Pn -sV -p 21 192.168.56.101
```

A opção `-n` foi utilizada depois de uma falha relacionada à resolução DNS do Nmap. A execução posterior terminou normalmente e identificou o host como ativo.

**Limitação do registro:** a versão exata do serviço não foi transcrita. Por isso, nenhuma versão é declarada aqui.

### 5.3 Verificação de login anônimo

Comando executado:

```bash
sudo nmap -n -Pn -p 21 --script ftp-anon 192.168.56.101
```

Resultado informado:

```text
Anonymous FTP login allowed
```

**Interpretação:** o serviço FTP aceitou autenticação anônima. O impacto depende dos diretórios e arquivos que a sessão consegue acessar.

### 5.4 Validação manual da sessão

Comando executado:

```bash
ftp 192.168.56.101
```

No pedido de usuário, foi informado `anonymous`; a senha foi deixada em branco.

**Resultado relatado:** o login foi aceito e o cliente apresentou o prompt `ftp>`.

Foram executados comandos de consulta:

```text
ls
pwd
ls -la
```

A listagem terminou com a mensagem:

```text
226 Directory send OK
```

O usuário relatou ter visto entradas de diretório com permissões iniciadas por `drwxr-xr-x`.

A sessão foi encerrada com:

```text
bye
```

**Interpretação:** além de aceitar o login anônimo, o serviço permitiu listar o conteúdo do diretório acessível à sessão. Não foi relatado download, alteração ou exclusão de arquivos.

### 5.5 Riscos observados

* Acesso ao serviço sem uma conta individual.
* Exposição de nomes e estrutura de diretórios acessíveis.
* Possível exposição de arquivos, dependendo do conteúdo e das permissões.
* Menor capacidade de atribuir ações a uma pessoa quando uma conta anônima é compartilhada.

### 5.6 Recomendações

1. Desabilitar o FTP anônimo quando não houver necessidade operacional.
2. Restringir permissões e diretórios acessíveis.
3. Preferir SFTP ou FTPS para proteger dados em trânsito.
4. Restringir o acesso por firewall e por rede de origem.
5. Monitorar logs de autenticação e acesso a arquivos.
6. Aplicar senhas fortes e controles contra tentativas repetidas.
7. Manter o serviço atualizado e remover contas desnecessárias.

## 6\. Medusa — reconhecimento da ferramenta

O Medusa estava instalado no Kali. Foram consultados a ajuda e os módulos disponíveis:

```bash
medusa -h
```

```bash
medusa -d
```

Foram identificados os seguintes módulos:

|Módulo|Descrição geral|
|-|-|
|`ftp`|Módulo de auditoria de autenticação FTP|
|`http`|Módulo de auditoria de autenticação HTTP compatível|
|`smbnt`|Módulo de auditoria de autenticação SMB/NTLM|

**Resultado comprovado:** os módulos `ftp`, `http` e `smbnt` apareceram na listagem da instalação.

**Importante:** a presença dos módulos não comprova que uma tentativa automatizada tenha sido executada. Não há evidência registrada de execução de força bruta com Medusa neste laboratório.

## 7\. Wordlist de laboratório

Foi criado o diretório de trabalho:

```bash
mkdir -p \~/labs/dio-medusa
cd \~/labs/dio-medusa
```

Foi criado o arquivo `senhas-lab.txt`, com o conteúdo abaixo:

```text
SenhaTeste123
LabDIO2026
LinuxLab456
```

O conteúdo foi conferido com:

```bash
cat senhas-lab.txt
```

**Resultado registrado:** as três entradas acima estavam presentes no arquivo.

A wordlist é fictícia e destinada exclusivamente ao laboratório. Não há registro de que ela tenha sido utilizada em uma execução do Medusa; portanto, não se afirma que alguma senha tenha sido descoberta.

## 8\. DVWA — status e registro de validação



Durante a conversa, foi indicada a abertura do endereço local `http://192.168.56.101/dvwa/`, mas não foi confirmado o carregamento da aplicação nem foram apresentados resultados de autenticação. Assim, não é possível declarar que o teste web foi concluído.

Para completar esta seção com evidência real, registre:

* se a página do DVWA abriu;
* qual conta de laboratório foi utilizada (não inclua a senha no relatório);
* qual nível de segurança estava selecionado;
* quais controles e mensagens foram observados;
* capturas de tela sem credenciais ou dados pessoais.

**Resultado:** ainda não validado. Não foram registrados logins automatizados, senhas aceitas ou bloqueios de conta no DVWA.

## 9\. SMB — status e registro de validação



O módulo `smbnt` foi encontrado na instalação do Medusa, mas isso não comprova que o serviço SMB do alvo tenha sido enumerado ou testado.

Para completar esta seção com evidência real, registre:

* se as portas/serviços SMB foram identificados no alvo;
* quais informações de serviço foram observadas;
* se a enumeração de usuários foi realmente possível;
* quais controles de autenticação e bloqueio foram observados;
* capturas de tela ou saídas de terminal sem credenciais.

**Resultado:** ainda não validado. Não há evidência registrada de usuários enumerados, password spraying executado ou autenticação SMB bem-sucedida.

## 10\. Quadro consolidado de evidências

|Atividade|Situação|Evidência disponível|
|-|-|-|
|Comunicação entre as VMs|Executada|4 respostas ao ping|
|Descoberta da porta FTP|Executada|`21/tcp open ftp`|
|Identificação de versão FTP|Parcial|Comando executado; versão não registrada|
|Verificação de FTP anônimo|Executada|`Anonymous FTP login allowed`|
|Login FTP manual anônimo|Executada|Login aceito; prompt `ftp>`|
|Listagem de diretório FTP|Executada|`226 Directory send OK`|
|Verificação dos módulos Medusa|Executada|`ftp`, `http`, `smbnt` listados|
|Criação da wordlist|Executada|Três entradas conferidas com `cat`|
|Força bruta FTP com Medusa|Não comprovada|Sem saída de execução|
|Teste de autenticação no DVWA|Pendente|Sem resultado apresentado|
|Enumeração/avaliação SMB|Pendente|Sem resultado apresentado|
|Password spraying SMB|Não comprovado|Sem saída de execução|

## 11\. Conclusão

A prática confirmou a comunicação entre as máquinas virtuais e identificou uma configuração insegura no serviço FTP do Metasploitable 2: a porta 21 estava aberta, o login anônimo foi aceito e a sessão permitiu listar diretórios.

Também foi confirmado que o Medusa estava instalado e disponibilizava os módulos `ftp`, `http` e `smbnt`. Uma wordlist fictícia foi criada e conferida.

Os testes automatizados com Medusa, a validação de autenticação no DVWA e a avaliação de SMB não possuem evidências suficientes para serem apresentados como concluídos. Eles permanecem pendentes de execução e registro. Essa separação torna o relatório fiel ao que foi efetivamente observado.

## 12\. Estrutura sugerida para o GitHub

```text
dio-kali-medusa-lab/
├── README.md
├── reports/
│   └── relatorio-ftp.md
├── wordlists/
│   └── senhas-lab.txt
└── images/
    └── (capturas de tela do laboratório)

