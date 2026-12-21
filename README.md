# Estudo de ataques de força bruta com Kali Linux e Medusa

Projeto de estudo desenvolvido para o desafio de cibersegurança da DIO, com foco em ataques de força bruta, segurança de credenciais e prevenção de acessos indevidos.

Optei pela abordagem teórica prevista no enunciado do desafio. A documentação apresenta o ambiente proposto nas aulas, os conceitos envolvidos nos três cenários e as medidas que podem ser adotadas para proteger os serviços. Não foram executados ataques nem realizadas instalações das máquinas virtuais nesta etapa.

## 1. Objetivo

O objetivo deste estudo é compreender como tentativas repetidas de autenticação podem comprometer serviços que utilizam usuário e senha e como a administração desses serviços pode reduzir esse risco.

A proposta do laboratório utiliza ferramentas de auditoria para avaliar três tipos de serviço: FTP, aplicações web e compartilhamento de arquivos via SMB.

## 2. Ambiente de laboratório proposto

Para uma futura execução prática, o ambiente seria composto pelas seguintes ferramentas:

| Ferramenta | Finalidade |
| --- | --- |
| VirtualBox | Executar as máquinas virtuais e controlar sua comunicação com a rede. |
| Kali Linux | Sistema voltado a testes de segurança, no qual seriam utilizadas as ferramentas de auditoria. |
| Metasploitable 2 | Máquina virtual intencionalmente vulnerável, utilizada como alvo autorizado de testes. |
| DVWA | Aplicação web desenvolvida para o estudo de vulnerabilidades em um ambiente controlado. |
| Nmap | Identificar hosts, portas e serviços disponíveis na rede autorizada. |
| Medusa | Avaliar a resistência de mecanismos de autenticação a tentativas automatizadas. |

As duas máquinas deveriam permanecer em uma rede isolada. O modo host-only do VirtualBox permite a comunicação entre as VMs e o computador hospedeiro sem conectá-las diretamente à rede física. Já o modo de rede interna permite a comunicação entre as máquinas virtuais sem incluir o hospedeiro. São modos diferentes, embora ambos possam ser utilizados para isolar o laboratório.

Não seria adequado expor o Metasploitable 2 ou o DVWA à internet, pois suas vulnerabilidades existem justamente para permitir o aprendizado.

## 3. Entendendo os ataques

### Força bruta e ataque de dicionário

Um ataque de força bruta consiste em tentar descobrir uma credencial por meio de várias tentativas. Em sua forma exaustiva, são exploradas combinações possíveis de caracteres. Já um ataque de dicionário utiliza uma lista de candidatos a senha, normalmente chamada de wordlist.

O problema não está apenas na existência de senhas fracas. A ausência de limites para tentativas de autenticação também facilita esse tipo de ataque.

Uma wordlist é um arquivo de texto em que cada linha representa uma possível senha. Em um laboratório, sua composição deve ser restrita a dados fictícios e contas criadas para o teste. Senhas pessoais ou credenciais reais de terceiros não devem ser incluídas no repositório.

### Password spraying

O password spraying é uma variação em que uma ou poucas senhas são testadas contra várias contas, em vez de concentrar todas as tentativas em um único usuário.

Essa diferença é importante para a prevenção. Um sistema que monitora apenas as falhas individuais de cada conta pode não perceber um conjunto de tentativas distribuídas entre vários usuários. Por isso, é necessário analisar também o comportamento geral das autenticações.

### Enumeração de usuários

A enumeração ocorre quando informações fornecidas por um sistema permitem identificar contas que existem nele. Um exemplo é a utilização de respostas diferentes para usuário inexistente e senha incorreta.

Essa exposição não significa necessariamente que uma conta foi comprometida, mas pode contribuir para tentativas posteriores de acesso indevido.

## 4. Papel do Nmap e do Medusa

O Nmap é utilizado na etapa de reconhecimento do ambiente. Sua função é ajudar a identificar quais serviços estão disponíveis e quais precisam ser avaliados. Uma porta aberta, por si só, não comprova a existência de uma vulnerabilidade.

O Medusa atua na etapa de avaliação da autenticação. Ele possui módulos para diferentes protocolos e permite testar credenciais em serviços autorizados. O resultado precisa ser analisado de acordo com o protocolo, a configuração do serviço e os limites definidos para o laboratório.

Para consultar as opções disponíveis nas ferramentas, podem ser utilizados os comandos abaixo em uma instalação do Kali Linux:

```bash
nmap --help
medusa -h
```

Esses comandos são referências para consulta, não registros de execução do laboratório.

## 5. Análise dos cenários propostos

### FTP

O FTP é um protocolo utilizado para transferência de arquivos. Quando configurado com autenticação por senha e sem controles adequados contra tentativas repetidas, pode ficar exposto a ataques de dicionário.

O FTP tradicional também não protege as credenciais por criptografia durante a comunicação. Isso representa um risco adicional que não depende da existência de força bruta.

Em um teste autorizado, o objetivo seria verificar a resistência da autenticação e confirmar se o serviço concede acesso somente mediante credenciais válidas. As permissões da conta também deveriam ser verificadas, pois o impacto de um acesso indevido depende dos arquivos disponíveis a ela.

**Medidas de prevenção:**

- Substituir FTP tradicional por SFTP ou outra alternativa que ofereça transporte protegido, quando possível.
- Remover contas desnecessárias e desabilitar acesso anônimo quando ele não for necessário.
- Limitar tentativas de autenticação e monitorar falhas.
- Restringir o acesso à rede e aplicar permissões mínimas sobre os arquivos.

### Aplicação web (DVWA)

O DVWA permite estudar vulnerabilidades em uma aplicação web criada para fins educacionais.

Neste cenário, o foco é o formulário de login. Uma aplicação que não controla tentativas repetidas pode permitir que a autenticação seja submetida diversas vezes sem uma intervenção defensiva. Além disso, respostas excessivamente detalhadas podem revelar informações sobre a existência de usuários.

Em um laboratório, a análise deveria verificar se uma autenticação inválida realmente é rejeitada, se existem limites para novas tentativas e se uma resposta de sucesso corresponde a uma sessão autenticada.

**Medidas de prevenção:**

- Implementar limitação de tentativas e atrasos progressivos.
- Utilizar autenticação multifator quando disponível.
- Padronizar as mensagens de falha de autenticação.
- Armazenar senhas utilizando funções de hash apropriadas, como Argon2id ou bcrypt, com parâmetros adequados e salt.
- Utilizar HTTPS e registrar eventos de autenticação.

### SMB

O SMB é um protocolo utilizado principalmente para compartilhamento de arquivos e outros recursos em rede.

Neste cenário, o estudo está relacionado à enumeração de usuários e ao password spraying. A reutilização de senhas entre contas pode aumentar o impacto desse tipo de incidente, especialmente quando usuários possuem acesso a recursos compartilhados.

Uma futura avaliação deveria observar os registros de autenticação e verificar se os mecanismos de defesa conseguem identificar falhas distribuídas entre diferentes contas.

**Medidas de prevenção:**

- Evitar senhas compartilhadas e desativar contas que não são mais utilizadas.
- Restringir o acesso ao SMB a redes e dispositivos autorizados.
- Manter o serviço atualizado e desativar versões obsoletas, como SMBv1, quando não forem necessárias.
- Revisar as permissões dos compartilhamentos.
- Correlacionar falhas de autenticação envolvendo múltiplos usuários.

## 6. Monitoramento e prevenção

A prevenção não depende de uma única configuração. Uma política que bloqueia contas após falhas consecutivas pode reduzir tentativas de força bruta, mas precisa ser planejada para evitar que usuários legítimos sejam bloqueados indiscriminadamente.

O monitoramento deve registrar, entre outras informações:

- Data e horário da tentativa.
- Conta envolvida e serviço acessado.
- Origem da conexão, quando disponível.
- Resultado da autenticação e eventuais bloqueios.

As senhas nunca devem ser incluídas nos logs.

Caso sejam identificadas tentativas suspeitas, é importante diferenciar falhas comuns de um possível ataque, revisar as contas envolvidas e verificar se houve autenticação bem-sucedida. Se houver indícios de comprometimento, devem ser adotadas ações como revogação de sessões, redefinição de credenciais e investigação do acesso.

## 7. Resultados esperados e validação

A tabela abaixo descreve os aspectos que deveriam ser verificados caso os testes fossem executados futuramente. Não representa resultados obtidos.

| Cenário | O que avaliar | Comportamento esperado após a mitigação |
| --- | --- | --- |
| FTP | Resistência a tentativas repetidas de login | Acesso restrito, falhas registradas e tentativas limitadas |
| DVWA | Proteção do formulário de autenticação | Respostas genéricas, limitação de tentativas e sessões protegidas |
| SMB | Detecção de falhas entre várias contas | Alertas de comportamento suspeito e acesso restrito aos compartilhamentos |

A validação prática exigiria registros, evidências e comparação entre o ambiente antes e depois da aplicação dos controles. Como esta entrega é documental, não há credenciais descobertas, resultados de acesso ou capturas de tela para apresentar.

## 8. Considerações finais

A principal conclusão deste estudo é que não basta proteger um sistema com uma tela de autenticação. É necessário considerar o que acontece quando alguém tenta utilizar credenciais inválidas repetidamente.

Entender a diferença entre várias tentativas em uma conta e tentativas distribuídas entre usuários ajuda a definir controles de segurança mais completos. Também é importante separar a função da ferramenta de reconhecimento, como o Nmap, da função de uma ferramenta de auditoria de credenciais, como o Medusa.

O aprofundamento prático desses conceitos fica como uma próxima etapa de aprendizado, em um laboratório isolado e autorizado.

## Referências

- [Material do desafio - DIO](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- [Kali Linux - Medusa](https://www.kali.org/tools/medusa/)
- [Nmap - Guia de referência](https://nmap.org/book/man.html)
- [Metasploitable 2 - Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA - Repositório oficial](https://github.com/digininja/DVWA)
- [VirtualBox - Modos de rede](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
- [OWASP - Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP - Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

