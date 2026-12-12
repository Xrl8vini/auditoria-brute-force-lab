# Resultados e Observações

## Ambiente
- Sistema: Kali Linux
- Virtualização: Oracle VirtualBox
- Laboratório previsto: Metasploitable 2 / DVWA
- Objetivo: avaliação de segurança de autenticação.

## Registro dos cenários

| Cenário | Situação |
|---|---|
| FTP | Pendente de avaliação |
| DVWA | Pendente de avaliação |
| SMB | Pendente de avaliação |

## Critérios observados
- Política de senhas.
- Proteção contra tentativas repetidas.
- Registro de autenticação.
- Controle de acesso.
- Mecanismos de bloqueio.

## Evidências
Nenhuma evidência prática foi registrada nesta versão.

## Conclusão parcial
A documentação inicial foi organizada. A avaliação prática ainda precisa ser realizada e registrada para permitir conclusões técnicas fundamentadas.

## Preparação e validação do laboratório

### Ambiente
- Auditor: Kali Linux.
- Alvo de laboratório: Metasploitable 2.
- Aplicação: DVWA.
- Rede privada Host-only: 192.168.56.0/24.
- IP Kali: 192.168.56.101.
- IP Metasploitable: 192.168.56.103.
- Acesso administrativo ao laboratório: SSH confirmado.

### Evidências de conectividade
- Ping entre Kali e Metasploitable: 2 enviados, 2 recebidos, 0% de perda.
- Latência média observada: 0,355 ms.
- Requisição HTTP ao DVWA: 302 Found.
- Redirecionamento observado: login.php.
- Apache ativo: 6 processos encontrados no diagnóstico.

### Situação dos cenários
- FTP: pendente.
- DVWA: aplicação localizada e resposta HTTP confirmada; avaliação funcional pendente.
- SMB: pendente.

