Com certeza\! Baseado na descrição do seu desafio, preparei um modelo de `README.md` pronto para você copiar, colar no seu repositório GitHub e preencher com seus achados.

Este modelo já inclui a estrutura, as seções e os placeholders para seus comandos e resultados.

-----

# 🛡️ Estudo de Ataques de Força Bruta e Mitigação

Este repositório documenta um projeto prático de auditoria de segurança, focado na simulação de ataques de força bruta. Utilizando **Kali Linux** e a ferramenta **Medusa**, exploramos vulnerabilidades em serviços comuns (FTP, Web e SMB) em ambientes de laboratório controlados, como **Metasploitable 2** e **DVWA**.

O objetivo principal é exercitar a execução desses ataques para, fundamentalmente, compreender como implementar medidas de prevenção e defesa eficazes.

## ⚠️ Aviso Ético

Todo o conteúdo e todas as técnicas demonstradas neste repositório têm fins **estritamente educacionais**. Todas as atividades foram realizadas exclusivamente em um ambiente de laboratório isolado e controlado (VMs em rede *host-only*), sem qualquer conexão ou impacto em sistemas reais.

**Não me responsabilizo pelo mau uso das informações aqui contidas. O uso de ferramentas de *pentest* contra sistemas sem autorização explícita é ilegal.**

-----

## 📚 Sumário

  * [Objetivos do Projeto](https://www.google.com/search?q=%23-objetivos-do-projeto)
  * [Ambiente de Laboratório](https://www.google.com/search?q=%23-ambiente-de-laborat%C3%B3rio)
      * [Ferramentas e VMs](https://www.google.com/search?q=%23ferramentas-e-vms)
      * [Configuração de Rede](https://www.google.com/search?q=%23configura%C3%A7%C3%A3o-de-rede)
  * [Cenários de Ataque Simulado](https://www.google.com/search?q=%23-cen%C3%A1rios-de-ataque-simulado)
      * [Cenário 1: Força Bruta em FTP (Metasploitable 2)](https://www.google.com/search?q=%23cen%C3%A1rio-1-for%C3%A7a-bruta-em-ftp-metasploitable-2)
      * [Cenário 2: Força Bruta em Formulário Web (DVWA)](https://www.google.com/search?q=%23cen%C3%A1rio-2-for%C3%A7a-bruta-em-formul%C3%A1rio-web-dvwa)
      * [Cenário 3: Password Spraying em SMB (Metasploitable 2)](https://www.google.com/search?q=%23cen%C3%A1rio-3-password-spraying-em-smb-metasploitable-2)
  * [Recomendações de Mitigação](https://www.google.com/search?q=%23-recomenda%C3%A7%C3%B5es-de-mitiga%C3%A7%C3%A3o)
  * [Reflexões e Aprendizados](https://www.google.com/search?q=%23-reflex%C3%B5es-e-aprendizados)

-----

## 🎯 Objetivos do Projeto

Ao concluir este estudo, fui capaz de:

  * Compreender a mecânica de ataques de força bruta em diferentes serviços (FTP, Web, SMB).
  * Utilizar o Kali Linux e o Medusa para realizar auditorias de segurança em um ambiente controlado.
  * Documentar processos técnicos de forma clara e estruturada.
  * Reconhecer vulnerabilidades comuns associadas a senhas fracas e propor medidas de mitigação.
  * Utilizar o GitHub como um portfólio técnico para compartilhar evidências e aprendizados.

-----

## 🔬 Ambiente de Laboratório

### Ferramentas e VMs

| Componente | Descrição |
| :--- | :--- |
| **Virtualizador** | Oracle VirtualBox |
| **Máquina Atacante** | Kali Linux |
| **Máquina Vítima 1** | Metasploitable 2 (Contém serviços FTP e SMB vulneráveis) |
| **Máquina Vítima 2** | DVWA (Damn Vulnerable Web Application) |
| **Ferramenta Principal** | Medusa (para ataques de força bruta) |

### Configuração de Rede

Para garantir um ambiente seguro e isolado, todas as Máquinas Virtuais (VMs) foram configuradas para usar uma **Rede Interna (Internal Network)** ou **Rede Exclusiva de Hospedeiro (Host-Only)** no VirtualBox.

  * **IP Kali Linux:** `[INSIRA O IP DO SEU KALI]`
  * **IP Metasploitable 2:** `[INSIRA O IP DO METASPLOITABLE]`
  * **IP DVWA:** `[INSIRA O IP DO DVWA]`

-----

## ⚔️ Cenários de Ataque Simulado

Aqui estão documentados os testes realizados.

### Cenário 1: Força Bruta em FTP (Metasploitable 2)

O serviço FTP (Porta 21) no Metasploitable 2 é notoriamente vulnerável e permite a autenticação de usuários.

  * **Objetivo:** Identificar credenciais válidas (usuário e senha) no serviço FTP.

  * **Ferramenta:** Medusa

  * **Wordlists Utilizadas:**

      * **Usuários:** `[Ex: /usr/share/wordlists/rockyou.txt, ou uma lista simples: user.txt]`
      * **Senhas:** `[Ex: /usr/share/wordlists/rockyou.txt, ou uma lista simples: pass.txt]`

  * **Comando de Execução:**

<!-- end list -->

```bash
# Insira o comando Medusa que você utilizou
# Exemplo:
medusa -h [IP_METASPLOITABLE] -U usuarios.txt -P senhas.txt -M ftp -t 6
```

  * **Resultados:**

`[Descreva o resultado aqui. Cole o output do terminal que mostra a credencial encontrada. Ex: "SUCESSO! Usuário: 'msfadmin', Senha: 'msfadmin'"]`

`[Opcional: Insira um screenshot da validação do acesso, ex: 'ftp [IP_METASPLOITABLE]' e logando com as credenciais]`

### Cenário 2: Força Bruta em Formulário Web (DVWA)

O DVWA possui um módulo "Brute Force" (GET) que simula uma página de login vulnerável.

  * **Objetivo:** Descobrir a senha do usuário `admin` no formulário de login.

  * **Ferramenta:** Medusa (Módulo `web-form`)

  * **Wordlist Utilizada:**

      * **Senhas:** `[Ex: pass.txt com senhas comuns]`

  * **Análise do Formulário:**

      * `[Descreva brevemente como você inspecionou o formulário para encontrar os parâmetros. Ex: 'Inspecionando o formulário, os parâmetros são 'username', 'password' e 'Login'. A página de falha contém a string "Username and/or password incorrect."']`

  * **Comando de Execução:**

<!-- end list -->

```bash
# Insira o comando Medusa que você utilizou
# Exemplo:
medusa -h [IP_DVWA] -u admin -P senhas.txt -M web-form -m FORM:"/dvwa/vulnerabilities/brute/" -m PARAMS:"username=^USER^&password=^PASS^&Login=Login" -m DENY:"Username and/or password incorrect."
```

  * **Resultados:**

`[Descreva o resultado aqui. Cole o output do terminal que mostra a senha encontrada. Ex: "SUCESSO! Usuário: 'admin', Senha: 'password'"]`

### Cenário 3: Password Spraying em SMB (Metasploitable 2)

Password Spraying é uma técnica onde testamos uma única senha (geralmente comum, ex: "Welcome123", "Verão2025") contra uma *lista* de usuários.

  * **Objetivo:** Identificar se algum usuário na rede possui uma senha fraca e comum, usando o serviço SMB (Porta 445).

  * **Ferramenta:** Medusa

  * **Passo 1 (Opcional): Enumeração de Usuários**

      * `[Se você fez enumeração, descreva aqui. Ex: 'Usei enum4linux para extrair uma lista de usuários do SMB.']`
      * **Lista de Usuários:** `[Ex: 'usuarios_smb.txt' (contendo msfadmin, user, etc.)]`

  * **Comando de Execução (Password Spraying):**

<!-- end list -->

```bash
# Insira o comando Medusa que você utilizou
# Exemplo testando a senha 'Welcome123' contra vários usuários:
medusa -h [IP_METASPLOITABLE] -U usuarios_smb.txt -p 'Welcome123' -M smbnt
```

  * **Resultados:**

`[Descreva o resultado. Se a senha 'Welcome123' não funcionou, documente isso. Se você tentou outra e funcionou (ex: 'msfadmin'), documente aqui.]`

-----

## 🛡️ Recomendações de Mitigação

A simulação desses ataques expõe vulnerabilidades críticas. As seguintes medidas de defesa são essenciais para prevenir ataques de força bruta:

1.  **Políticas de Senha Fortes:**

      * Exigir complexidade (maiúsculas, minúsculas, números, símbolos).
      * Definir um comprimento mínimo (ex: 12-16 caracteres).
      * Forçar a troca periódica de senhas.

2.  **Bloqueio de Contas (Account Lockout):**

      * Implementar um limite de tentativas de login falhas (ex: 5 tentativas).
      * Bloquear a conta por um período determinado (ex: 15 minutos) ou exigir desbloqueio manual pelo administrador.

3.  **Monitoramento e Alertas:**

      * Configurar alertas (via SIEM ou scripts) para notificar administradores sobre um grande número de falhas de login de um mesmo IP ou em uma mesma conta.
      * Ferramentas como **Fail2ban** são excelentes para automatizar o bloqueio de IPs de origem.

4.  **CAPTCHA:**

      * Implementar reCAPTCHA ou similar em formulários web para prevenir a automação de logins.

5.  **Autenticação Multifator (MFA):**

      * **A medida mais eficaz.** Mesmo que um atacante descubra a senha, ele não poderá acessar a conta sem o segundo fator (ex: token, notificação no celular, etc.).

6.  **Desabilitar Serviços Desnecessários:**

      * Se o FTP ou SMB não são estritamente necessários, devem ser desabilitados da máquina.

-----

## 💡 Reflexões e Aprendizados

`[Este é o seu espaço pessoal. Descreva o que você aprendeu com este desafio.]`

`[Exemplos de tópicos para abordar:]`

  * `[Qual foi a maior dificuldade? (Ex: acertar os parâmetros do Medusa para o módulo web-form)]`
  * `[O que surpreendeu você? (Ex: a rapidez com que senhas simples são quebradas)]`
  * `[Quais ferramentas alternativas você pesquisou? (Ex: Hydra, Nmap scripts)]`
  * `[Como este exercício muda sua perspectiva como desenvolvedor/engenheiro? (Ex: a importância de nunca usar credenciais padrão)]`

-----

mynamoto
