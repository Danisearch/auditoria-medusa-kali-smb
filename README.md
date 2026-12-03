# Auditoria controlada de autenticação SMB com Kali Linux e Medusa

Projeto prático de cibersegurança desenvolvido em laboratório virtual para estudar enumeração e tentativas de autenticação em SMB, observar o risco de credenciais fracas ou padrão e propor medidas de prevenção.

## Escopo e autorização

Todos os testes descritos aqui foram realizados no ambiente virtual de laboratório, contra a VM Metasploitable 2 identificada como `192.168.56.4`. Não direcione os comandos ou wordlists para sistemas de terceiros. As listas são apenas material de teste; nunca use nem publique senhas pessoais ou reutilizadas.

## Ambiente

| Componente | Detalhe |
|---|---|
| Virtualizador | Oracle VirtualBox |
| Máquina de auditoria | Kali Linux |
| Alvo vulnerável | Metasploitable 2 |
| IP do Kali | `192.168.56.3/24` |
| IP do alvo | `192.168.56.4/24` |
| Rede | Host-only nas duas VMs, adaptador `vboxnet0` |

## Preparação e reconhecimento

A conectividade foi validada com `ping`: 4 pacotes enviados, 4 recebidos e nenhuma perda. O reconhecimento da porta FTP foi feito com:

```bash
nmap -sV -p 21 192.168.56.4
```

O resultado identificou `21/tcp` como aberto, com `vsftpd 2.3.4`. Esse achado foi registrado como reconhecimento do serviço; não é evidência de autenticação FTP.

## Cenário realizado — enumeração e password spraying em SMB

### Enumeração

Foi usado o enum4linux contra o alvo do laboratório. A saída registrada em `enum4_output.txt` identificou o grupo de trabalho `WORKGROUP`. A captura também mostra informações conhecidas de usuários, mas a lista completa não é reproduzida aqui.

### Teste de autenticação

A captura da execução do Medusa mostra o módulo SMB (`smbnt`) testando usuários e senhas dos arquivos locais `smb_users.txt` e `pass.txt`, com uma tarefa simultânea. O alvo exibido é `192.168.56.4`. O resultado mostrou uma autenticação válida para a conta de laboratório `msfadmin`, com acesso permitido ao recurso `ADMIN$`.

O comando exato não foi preservado no material compartilhado. Para reproduzir o teste no mesmo laboratório, o comando usado deve ser registrado aqui, após conferi-lo no histórico do terminal:

```text
[Inserir o comando exato executado, sem incluir senhas]
```

As listas usadas devem ser mantidas somente se contiverem valores fictícios para o laboratório. Não publique credenciais reais. A captura original revela a senha encontrada em texto claro; publique uma cópia recortada ou borrada que esconda essa linha.

### Interpretação

O teste demonstra que uma credencial fraca ou padrão pode permitir autenticação SMB e acesso a um compartilhamento administrativo. A enumeração de usuários ajuda a entender a superfície de autenticação do serviço, por isso deve ser limitada e monitorada em ambientes reais.

### Medidas de prevenção

- Remover ou alterar contas e senhas padrão; adotar senhas únicas e fortes.
- Restringir SMB às redes e aos dispositivos que realmente precisam dele, bloqueando o acesso externo.
- Desativar SMBv1 quando não for necessário e manter sistemas atualizados.
- Aplicar bloqueio temporário ou atraso após falhas repetidas, com cuidado para evitar abuso de bloqueio de contas.
- Monitorar falhas e sucessos de autenticação, enumeração e acesso a compartilhamentos administrativos; gerar alertas para padrões anormais.
- Aplicar o menor privilégio e revisar permissões de compartilhamentos administrativos.

## Cenários não incluídos

O FTP foi identificado durante o reconhecimento, mas não há evidência compartilhada de um teste de autenticação com Medusa. O cenário de formulário web do DVWA também não foi demonstrado. Este projeto foi adaptado para aprofundar o cenário SMB, uma possibilidade prevista no enunciado flexível.

## Aprendizados

- Enumeração e password spraying são etapas distintas: a primeira coleta informações; a segunda testa combinações de credenciais.
- Credenciais padrão ou fracas podem levar a acesso não autorizado a recursos SMB.
- Limitar a taxa e o escopo do teste, usar uma VM vulnerável e manter a rede isolada são partes essenciais de um exercício seguro.
- A prevenção combina política de senhas, restrição de rede, menor privilégio e monitoramento.

## Evidências

Adicionar em `images/` capturas do ambiente e dos resultados, depois de revisar cada imagem para remover senhas, dados pessoais e informações fora do laboratório. Os arquivos de wordlist não devem conter credenciais reais.

## Referências

- [Kali Linux — documentação oficial](https://www.kali.org/docs/virtualization/)
- [Medusa — documentação](https://jmk-foofus.github.io/medusa/medusa.html)
- [DVWA — repositório oficial](https://github.com/digininja/DVWA)
- [Nmap — manual oficial](https://nmap.org/book/)
