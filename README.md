# Auditoria de Segurança de Autenticação com Kali Linux e Medusa

Projeto educacional desenvolvido durante o curso **Santander Cibersegurança: Do Zero à Prática**, na plataforma DIO.

O objetivo é compreender os riscos relacionados à autenticação, estudar ataques de força bruta e password spraying e documentar a preparação de um laboratório virtual controlado.

> **Aviso:** projeto exclusivamente educacional. O laboratório deve permanecer isolado e qualquer avaliação deve ocorrer somente em sistemas próprios ou expressamente autorizados.

## Objetivos

- Compreender os conceitos de força bruta e password spraying.
- Conhecer o uso de ferramentas de auditoria, incluindo Medusa.
- Preparar um laboratório virtual isolado.
- Estudar riscos de autenticação em serviços de rede e aplicações web.
- Documentar resultados verificáveis e medidas de mitigação.

## Ambiente utilizado

| Componente | Descrição |
|---|---|
| Virtualização | Oracle VirtualBox |
| Sistema de auditoria | Kali Linux |
| Sistema de laboratório | Metasploitable 2 |
| Aplicação web | DVWA, hospedada no Metasploitable 2 |
| Rede | Host-only |
| Sub-rede | `192.168.56.0/24` |
| IP Kali | `192.168.56.101` |
| IP Metasploitable 2 | `192.168.56.103` |

O laboratório utiliza duas máquinas virtuais. O DVWA é uma aplicação hospedada dentro do Metasploitable 2, não uma terceira VM.

## Cenários estudados

- **FTP:** riscos de autenticação e controles de proteção do serviço.
- **DVWA:** aplicação web vulnerável utilizada para estudar autenticação.
- **SMB:** riscos relacionados à autenticação e ao acesso a compartilhamentos.
- **Medusa:** ferramenta estudada conceitualmente no contexto de auditorias autorizadas.

## Resultados confirmados

Durante a preparação do laboratório foram registradas as seguintes validações:

- Comunicação entre Kali Linux e Metasploitable 2 pela rede Host-only.
- Ping: 2 pacotes enviados, 2 recebidos e 0% de perda.
- Acesso SSH ao ambiente de laboratório confirmado.
- DVWA localizada no Metasploitable 2.
- Resposta HTTP `302 Found`, com redirecionamento para `login.php`.
- Serviço Apache identificado como ativo durante o diagnóstico.

Consulte [resultados.md](resultados.md) para os registros e as limitações da avaliação.

## Limitações e transparência

Os cenários de autenticação FTP, DVWA e SMB não foram concluídos como testes funcionais de credenciais.

Não há resultados de tentativas automatizadas, enumeração de usuários, validação de senhas ou obtenção de acesso registrados neste projeto. A ferramenta Medusa foi estudada, mas sua execução não é apresentada como evidência.

A documentação diferencia as verificações realmente realizadas dos cenários que permaneceram como estudo.

## Estrutura do repositório

- `README.md`: apresentação e resumo do projeto.
- `metodologia.md`: metodologia e critérios de avaliação.
- `resultados.md`: validações realizadas e observações.
- `mitigacoes.md`: recomendações defensivas.
- `evidencias/`: organização das evidências.

## Medidas de mitigação

As recomendações incluem:

- Utilização de senhas longas e exclusivas.
- Autenticação multifator, quando disponível.
- Limitação de tentativas de autenticação.
- Monitoramento de eventos e acessos suspeitos.
- Restrição de serviços desnecessários.
- Atualização dos sistemas e aplicação do princípio do menor privilégio.

Consulte [mitigacoes.md](mitigacoes.md).

## Conclusão

O projeto permitiu preparar e validar a comunicação de um laboratório virtual com Kali Linux e Metasploitable 2, localizar o DVWA e registrar evidências de disponibilidade HTTP.

Também foram estudados os riscos relacionados à autenticação e organizadas recomendações de prevenção.

Os cenários funcionais de FTP, DVWA e SMB não foram executados. Por isso, não são apresentadas conclusões sobre obtenção de credenciais ou exploração prática desses serviços.

O trabalho prioriza documentação técnica, evidências verificáveis, responsabilidade e transparência.

---

**Autor:** Vinicius
**Finalidade:** estudo e portfólio educacional em Cibersegurança.
