# Auditoria de autenticação SMB com Kali Linux e Medusa

Projeto prático realizado em um laboratório virtual para estudar enumeração de usuários e tentativas de autenticação SMB com o Medusa.

## Escopo

Os testes foram realizados na VM Metasploitable 2, dentro da rede virtual Host-only do VirtualBox. O alvo usado foi `192.168.56.4`.

## Ambiente

| Componente | Detalhe |
|---|---|
| Virtualizador | Oracle VirtualBox |
| Máquina de auditoria | Kali Linux |
| Alvo | Metasploitable 2 |
| IP do Kali | `192.168.56.3/24` |
| IP do alvo | `192.168.56.4/24` |
| Rede | Host-only, adaptador `vboxnet0` |

## Preparação e reconhecimento

A conexão entre as máquinas foi confirmada com `ping`: quatro pacotes enviados e recebidos, sem perda.

O reconhecimento da porta FTP foi feito com:

```bash
nmap -sV -p 21 192.168.56.4
```

O Nmap identificou a porta `21/tcp` aberta, com o serviço `vsftpd 2.3.4`. O FTP foi apenas identificado; não foi realizado teste de autenticação nesse serviço.

## Enumeração e teste de autenticação SMB

A enumeração com o enum4linux identificou o grupo de trabalho `WORKGROUP` e informações de usuários do ambiente. O teste de autenticação foi feito com o Medusa, usando os arquivos locais `smb_users.txt` e `pass.txt`:

```bash
medusa -h 192.168.56.4 -U smb_users.txt -P pass.txt -M smbnt -t 1
```

A saída do Medusa indicou uma autenticação aceita para a conta de laboratório `msfadmin`, com acesso permitido ao recurso `ADMIN$`. O teste foi direcionado à VM Metasploitable 2.

## Análise e prevenção

O resultado mostra que uma credencial fraca ou padrão pode permitir acesso a compartilhamentos SMB. Para reduzir esse risco, é recomendável remover ou alterar contas padrão, usar senhas fortes e únicas, restringir SMB aos dispositivos que precisam do serviço, desativar SMBv1 quando não for necessário, aplicar o menor privilégio e monitorar falhas e sucessos de autenticação.

## Cenários não realizados

O FTP foi identificado, mas não foi testado com o Medusa. Também não foi realizado o cenário de formulário web no DVWA. O projeto foi concentrado na enumeração e no teste de autenticação SMB.

## Aprendizados

Com a enumeração, consegui identificar informações que o serviço SMB deixava visíveis. Depois, usei o password spraying para testar as combinações de usuários e senhas da lista de laboratório. O teste mostrou como uma credencial padrão pode permitir acesso ao serviço e por que é importante trocá-la, restringir quem pode acessar o SMB e acompanhar os registros de autenticação.

## Evidências

A captura abaixo mostra o resultado do Medusa. Os demais registros de tentativa e os valores de senha foram ocultados para publicação.

![Resultado do teste SMB](Images/medusa-smb-redacted.png)

## Referência

- [Santander — Cibersegurança do Zero à Prática (DIO)](https://web.dio.me/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica)
