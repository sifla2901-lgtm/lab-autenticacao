# Laboratório de autenticação com Kali, Metasploitable 2 e DVWA

## Objetivo

Documentar a preparação de um laboratório local para estudar autenticação, serviços de rede e medidas de prevenção contra tentativas repetidas de login. O ambiente foi montado em máquinas virtuais próprias no VirtualBox.

## Escopo e segurança

Os testes foram realizados entre VMs próprias na rede **Somente hospedeiro (Host-only)**, restringindo a comunicação ao host e às VMs participantes. Durante a instalação do DVWA, o Ubuntu usou NAT temporariamente para baixar pacotes; depois a rede foi restaurada para *host-only*.

O DVWA é intencionalmente vulnerável. Ele não deve ser exposto à internet nem usado com contas ou senhas pessoais. [O projeto oficial do DVWA alerta para esse cuidado](https://github.com/digininja/DVWA).

## Ambiente

| Máquina virtual | Função | IP observado |
|---|---|---|
| Kali Linux | Estação de análise | `192.168.56.101` |
| Metasploitable 2 | Alvo de laboratório; FTP | `192.168.56.102` |
| Ubuntu Server | Hospeda o DVWA | `192.168.56.103` |

Os endereços foram observados durante os testes e podem mudar se a rede virtual for reconfigurada.

## Preparação do Ubuntu e do DVWA

No Ubuntu Server foram instalados Apache, MariaDB, PHP, o módulo PHP para MySQL/MariaDB e Git. O código do DVWA foi obtido do [repositório oficial](https://github.com/digininja/DVWA).

O ambiente exigiu ajustes na extensão `mysqli` do PHP e nas permissões do usuário local do banco. As credenciais do sistema e do banco foram omitidas deste documento.

O DVWA ficou acessível a partir do Kali em:

```text
http://192.168.56.103/dvwa
```

## Testes realizados e observações

### Comunicação entre Kali e Metasploitable 2

No Kali, foi executado:

```bash
ping -c 4 192.168.56.102
```

**Resultado observado:** quatro pacotes recebidos, sem perda. Isso confirmou a comunicação entre as duas VMs naquele momento.

### Serviço FTP no Metasploitable 2

No Metasploitable 2, foi usado:

```bash
netstat -tln
```

**Resultado observado:** a porta `21` apareceu em estado `LISTEN`. Isso indica que havia um serviço aguardando conexões nessa porta. Não foi realizada validação de senha nem força bruta FTP nesta etapa.

### DVWA no Ubuntu Server

- A página do DVWA abriu a partir do Kali.
- O painel protegido foi acessado com a conta padrão do próprio laboratório. A senha não é publicada neste relatório.
- Uma tentativa inválida exibiu uma mensagem de credenciais incorretas e mencionou a possibilidade de bloqueio após várias falhas.
- A mensagem não confirmou, por si só, que a conta tenha sido efetivamente bloqueada.
- Não foi realizada automação de tentativas no formulário web; o resultado documentado é uma observação manual.
- Durante a configuração, um erro HTTP 500 foi investigado. A causa observada envolveu a extensão `mysqli` e o acesso do usuário local ao banco; após os ajustes, o painel abriu.

### SMB no Metasploitable 2

- Inicialmente, as portas SMB não estavam em escuta. Após iniciar o serviço Samba na VM, a porta `445` apareceu aberta no teste feito pelo Kali.
- A listagem SMB anônima foi aceita (`Anonymous login successful`).
- Foram listados os compartilhamentos `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`.
- O teste `enum4linux -U 192.168.56.102` também conseguiu enumerar contas com sessão anônima. A saída incluiu contas do sistema e de serviços, além de `msfadmin` e `user`.
- O campo `Known Usernames` da saída é uma lista de nomes comuns consultados pela ferramenta; os nomes confirmados aparecem nas linhas `Account:` e `user:[...]`.
- Esta etapa confirmou exposição de informações por SMB sem autenticação.

#### Password spraying controlado

- Para limitar o impacto, foram criadas duas contas descartáveis de laboratório (`labtest1` e `labtest2`); não foram usadas as contas de sistema enumeradas.
- Foi feita uma única rodada do Medusa com o módulo `smbnt`, uma senha candidata e concorrência `1`, contra as duas contas de teste.
- Resultado observado: o Medusa reportou uma combinação válida para `labtest1` e nenhuma combinação válida para `labtest2`.
- Para `labtest1`, o módulo reportou `ADMIN$ - Access Allowed`. Na listagem feita com `smbclient`, `ADMIN$` apareceu como tipo `IPC`, e não foi encontrada uma seção `[ADMIN$]` explícita no `smb.conf`. Portanto, esse retorno foi registrado como resultado da conexão ao compartilhamento; não como prova de privilégio administrativo local.
- O teste foi pequeno e não mediu limite de taxa, bloqueio de conta ou resistência a uma campanha mais longa.

#### Mitigação aplicada e reteste

- Foi salvo um snapshot da VM Metasploitable 2 antes da mudança.
- Na seção `[global]` de `/etc/samba/smb.conf`, foi adicionada a opção `restrict anonymous = 2` e o Samba foi reiniciado.
- Após a mudança, `smbclient` ainda informou `Anonymous login successful`, mas a conexão à árvore retornou `NT_STATUS_ACCESS_DENIED`; os compartilhamentos deixaram de ser listados anonimamente.
- O reteste confirmou que essa configuração bloqueou a listagem anônima observada neste laboratório, mas não que toda sessão anônima tenha sido recusada.
- Depois da rodada controlada, a senha da conta descartável `labtest1` foi substituída por uma senha forte e exclusiva. A repetição com a senha candidata anterior não reportou `ACCOUNT FOUND`.
- Este reteste demonstra que a senha antiga deixou de funcionar para as contas de teste. Ele não valida bloqueio de conta nem limitação de taxa, que continuam como recomendações não testadas.

## Recomendações de mitigação

- Substituir FTP tradicional por SFTP e preferir autenticação por chave SSH.
- Aplicar limitação de taxa às tentativas de autenticação.
- Usar atrasos progressivos entre tentativas e bloqueio temporário após um limite definido.
- Registrar falhas e alertar sobre padrões incomuns de autenticação.
- Considerar autenticação multifator para contas importantes.
- Definir limites de bloqueio com cuidado para reduzir bloqueios indevidos de usuários legítimos.

## Evidências

As capturas abaixo foram salvas em `images/`. Elas registram conectividade, bloqueio da listagem SMB anônima, acesso ao DVWA e FTP em escuta.

![Ping do Kali para o Metasploitable 2](images/01-conectividade.png)

![Acesso anônimo SMB bloqueado após a mitigação](images/02-smb-anonimo-bloqueado.png)

![Painel do DVWA no Ubuntu Server](images/03-dvwa-painel.png)

![Serviço FTP em escuta na porta 21](images/04-ftp-listen.png)

## Limitações e próximos passos

Este documento separa resultados confirmados de testes que não foram feitos. Não apresente recomendações como se fossem medidas testadas.

- [x] Registrar capturas de tela do ping, do bloqueio SMB anônimo, da porta FTP em escuta e do painel DVWA em `images/`.
- [x] Documentar que o FTP estava em escuta e que autenticação/força bruta FTP não foram testadas.
- [x] Documentar a observação manual do formulário DVWA e a limitação sobre bloqueio/automação.
- [x] Registrar a disponibilidade da porta SMB e os compartilhamentos listados anonimamente.
- [x] Registrar a enumeração anônima de contas SMB e comparar o resultado após a mitigação.
- [x] Registrar a rodada pequena de password spraying contra contas descartáveis.
- [x] Revisar a interpretação de `ADMIN$ - Access Allowed`: a listagem o mostrou como tipo `IPC`; não houve validação de privilégio administrativo local.
- [x] Retestar a senha candidata antiga depois de fortalecer a senha de `labtest1`.
- [ ] Validar mitigação contra tentativas repetidas (limitação de taxa, atraso ou bloqueio temporário), se aplicável ao ambiente.
- [x] Revisar os IPs durante a captura das evidências.
- [x] Escrever uma reflexão pessoal sobre os aprendizados.
- [ ] Criar ou escolher o repositório GitHub e enviar o link e a descrição pelo botão **Entregar Projeto** na DIO.

## Reflexão

Este laboratório mostrou como restringir sessões anônimas pode reduzir a superfície de ataque. Também reforçou a importância do princípio do menor privilégio, inclusive ao preparar contas descartáveis para testes. Por fim, aprendi que resultados negativos — como uma listagem SMB negada após a mitigação — também têm valor e devem ser registrados, pois ajudam a demonstrar o efeito de uma defesa.

## Estrutura prevista

```text
lab-autenticacao/
├── README.md
└── images/
```

Wordlists e scripts só devem ser adicionados se forem realmente usados no laboratório e se não contiverem dados pessoais ou credenciais reutilizadas.

## Referências

- [DVWA — repositório oficial](https://github.com/digininja/DVWA)
- [VirtualBox — documentação](https://www.virtualbox.org/wiki/Documentation)

## Entrega

- Repositório: [adicione aqui o link do seu repositório]
- Descrição para a DIO: [escreva uma frase curta sobre o que você montou e aprendeu]
