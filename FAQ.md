# Overtime — FAQ e solução de problemas

[Início](README.md) · [Guia](USER_GUIDE.md)

## O Overtime é gratuito?

Sim. O projeto é distribuído gratuitamente, sem funcionalidades pagas ou anúncios próprios.

## Qual a diferença entre instalador e portátil?

O instalador cria atalhos e registra a instalação para o usuário atual. O ZIP pode ser extraído e executado sem instalação. Ambos utilizam %LOCALAPPDATA%\Overtime para configurações e logs. O portátil não é um ambiente de configuração isolado.

## Por que a v0.9.10 mostra RC1?

A release preserva o executável do RC1 aprovado nos testes práticos. A versão numérica é 0.9.10; o rótulo RC1 permanece. O Update Center não considera a mesma versão numérica uma atualização.

## Como verificar o download

Baixe SHA256SUMS.txt da mesma release oficial. No PowerShell, na pasta dos downloads, execute:

```powershell
Get-FileHash .\Overtime_Setup_0.9.10.exe -Algorithm SHA256
Get-FileHash .\Overtime_Portable_0.9.10.zip -Algorithm SHA256
```

Compare o hash do arquivo escolhido com a linha correspondente em SHA256SUMS.txt. Se não coincidir, não execute o arquivo. A coincidência comprova integridade em relação à referência, não identidade do desenvolvedor. Os binários atuais não são assinados digitalmente.

## Por que o programa ou um antivírus exibe um alerta?

A aplicação utiliza hooks de entrada e emissão de eventos de teclado e mouse, e os pacotes ainda são unsigned. Um alerta pode ter diferentes causas; não é prova de falso positivo. Verifique a origem, o hash e os resultados da proteção do seu computador. Não desative o antivírus para instalar o Overtime. Se houver dúvida, não execute e abra uma issue.

## Uma ação não funciona

Confira se o motor está ativo, se a ação está habilitada, se o bind está configurado e se não existe conflito com General. A versão atual limita a automação a destinos reconhecidos pelo motor; não funciona em qualquer janela. Teste em um ambiente permitido e verifique se a ação para ao trocar o foco. A aceitação do input pelo aplicativo de destino não é garantida.

## O motor parou ou uma tecla parece presa

Pressione F6, confira o estado OFF e solte as teclas físicas. Se persistir, encerre o Overtime completamente. Não continue a execução se uma saída permanecer ativa. Registre a versão e as etapas para reproduzir a falha em uma issue.

## O Update Center não encontrou uma versão

Confirme a conexão e consulte [Releases](https://github.com/bebellchior/Overtime-/releases). O checker ignora drafts e compara versões numéricas. Betas publicadas também podem ser identificadas. Downloads e instalação são manuais.

## Como desinstalar ou fazer backup?

Feche a aplicação e use Aplicativos instalados do Windows para remover a instalação. As configurações ficam em %LOCALAPPDATA%\Overtime; copie a pasta antes de atualizar ou remover. A desinstalação foi projetada para manter os dados locais, mas a validação completa ainda está pendente. Para remover dados manualmente, feche o Overtime e exclua a pasta apenas se não precisar mais dos perfis, temas e logs.

## Como reportar um problema?

Abra uma [issue](https://github.com/bebellchior/Overtime-/issues/new/choose) com versão do Overtime, versão do Windows, passos de reprodução, resultado esperado e observado. Se necessário, envie somente trechos relevantes do log, revisados para remover dados pessoais. Não publique credenciais, configurações privadas ou logs completos.
