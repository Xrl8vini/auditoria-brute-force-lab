# Resultados e Observações

## 1. Ambiente utilizado

| Item | Valor |
|---|---|
| Sistema de auditoria | Kali Linux |
| Sistema de laboratório | Metasploitable 2 |
| Aplicação web | DVWA |
| Virtualização | Oracle VirtualBox |
| Rede | Host-only |
| Sub-rede | `192.168.56.0/24` |
| IP Kali | `192.168.56.101` |
| IP Metasploitable 2 | `192.168.56.103` |

O ambiente utiliza duas máquinas virtuais. A aplicação DVWA está hospedada no Metasploitable 2.

## 2. Validações realizadas

| Verificação | Resultado | Interpretação |
|---|---|---|
| Comunicação ICMP entre as VMs | 2 enviados, 2 recebidos, 0% de perda | Comunicação confirmada |
| Acesso SSH ao laboratório | Confirmado | Acesso ao ambiente de teste disponível |
| Resposta HTTP do DVWA | `302 Found` | Servidor respondeu à requisição |
| Redirecionamento do DVWA | `login.php` | Aplicação direcionou para a página de login |
| Processo Apache | 6 processos observados | Serviço web ativo durante o diagnóstico |

### Observação sobre o DVWA

A resposta HTTP `302 Found` confirma que o servidor respondeu e indicou um redirecionamento para `login.php`.

Essa observação comprova disponibilidade HTTP naquele momento, mas não comprova autenticação bem-sucedida nem validação funcional do formulário.

## 3. Situação dos cenários

| Cenário | Situação | Resultado disponível |
|---|---|---|
| FTP | Não executado | Nenhum resultado de autenticação coletado |
| DVWA | Disponibilidade HTTP validada | Formulário localizado; autenticação funcional não testada |
| SMB | Não executado | Nenhuma avaliação de autenticação registrada |
| Medusa | Estudada conceitualmente | Nenhuma execução registrada |

## 4. Critérios de segurança estudados

- Política de senhas e utilização de credenciais exclusivas.
- Proteção contra tentativas repetidas de autenticação.
- Autenticação multifator, quando disponível.
- Registro e monitoramento de eventos.
- Controle de acesso e princípio do menor privilégio.
- Restrição de serviços e exposição de rede.

## 5. Limitações

- FTP e SMB não foram avaliados funcionalmente.
- A autenticação do formulário DVWA não foi testada.
- Não foram registrados resultados de tentativas automatizadas ou validação de credenciais.
- A resposta HTTP do DVWA representa somente uma verificação de disponibilidade e redirecionamento.
- As observações se limitam ao laboratório e ao momento das verificações.

## 6. Conclusão técnica

A preparação do laboratório foi realizada e a comunicação entre Kali Linux e Metasploitable 2 foi validada pela rede Host-only.

Também foi identificada a aplicação DVWA e confirmada sua resposta HTTP com redirecionamento para a página de login.

O projeto permitiu documentar a arquitetura do ambiente, estudar os riscos de autenticação e organizar critérios de avaliação e recomendações defensivas.

Entretanto, FTP, SMB e os testes funcionais de autenticação no DVWA permaneceram sem execução. Portanto, não é correto afirmar que houve obtenção de credenciais ou comprovação prática de vulnerabilidades nesses serviços.

A principal conclusão é que uma auditoria responsável deve apresentar evidências verificáveis, registrar suas limitações e evitar conclusões que não sejam sustentadas pelos testes realizados.
