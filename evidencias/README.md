# Evidências do Laboratório

Esta pasta organiza os registros verificáveis do projeto de auditoria desenvolvido em ambiente isolado no VirtualBox.

## 1. Verificações confirmadas

- Comunicação ICMP entre Kali Linux e Metasploitable 2.
- Acesso SSH ao Metasploitable 2.
- Resposta HTTP do DVWA com status `302 Found`.
- Redirecionamento da aplicação para `login.php`.
- Serviço Apache ativo durante o diagnóstico.

## 2. Cenários não executados

- FTP: sem teste funcional registrado.
- DVWA: disponibilidade HTTP confirmada, autenticação não testada.
- SMB: sem teste funcional registrado.
- Medusa: estudo conceitual, sem execução registrada.

## 3. Organização de futuras evidências

Caso novos registros sejam produzidos, poderão ser organizados nesta pasta por cenário, com data e descrição do procedimento realizado.

## 4. Cuidados com os registros

- Não incluir senhas, tokens ou credenciais.
- Não incluir dados pessoais.
- Não apresentar resultados não verificados como evidências.
- Manter os registros restritos ao laboratório autorizado.
