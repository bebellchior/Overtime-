# Overtime — Privacidade e dados locais

Escopo: comportamento documentado da versão 0.9.10, com base no código próprio do aplicativo.

## Dados no computador

O Overtime utiliza %LOCALAPPDATA%\Overtime para armazenar perfis, binds e sequências configuradas, preferências de aparência, temas, imagens importadas, preferências sonoras, backups de migração e logs de diagnóstico. O portátil usa a mesma pasta.

Os logs registram versão, informações do runtime e do sistema, eventos do motor, erros e métricas como CPU, memória e duração de sessão. Podem conter nomes de ações configuradas ou informações incidentais presentes em mensagens de erro. Não são projetados para registrar a digitação contínua ou o conteúdo de documentos.

## Captura de entrada

O programa usa hooks de teclado e mouse para reconhecer binds, capturar teclas quando solicitado e controlar a execução de ações. Isso não equivale a uma auditoria de todas as dependências externas. O código próprio não contém mecanismo de envio automático dos logs ou perfis a um servidor de telemetria.

## Conexão externa

O Update Center consulta metadados públicos das releases na API do GitHub na inicialização e quando o usuário solicita uma verificação. A consulta utiliza um identificador de versão do aplicativo no User-Agent e não envia credenciais, perfis ou logs. O GitHub pode processar informações normais da conexão, como endereço IP. Ao abrir uma release ou um link de créditos, o navegador acessa o serviço externo correspondente.

Consulte a [política de privacidade do GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Controle do usuário

Feche o aplicativo para copiar, revisar ou excluir seus dados locais. Excluir a pasta pode apagar configurações e temas. A desinstalação foi projetada para preservar esses dados. Não envie logs ou perfis completos em issues públicas sem revisão.

Para dúvidas ou correções deste documento, use as [issues](https://github.com/bebellchior/Overtime-/issues).
