# Overtime — Guia de uso

[Início](README.md) · [FAQ](FAQ.md) · [Privacidade](PRIVACY.md)

## Instalação

Requisitos da beta 0.9.10: Windows 10 versão 2004 ou posterior, x64. O runtime .NET está incluído.

1. Abra a [release oficial](https://github.com/bebellchior/Overtime-/releases/tag/v0.9.10).
2. Baixe o instalador ou o ZIP portátil e confira o SHA-256 conforme o [FAQ](FAQ.md#como-verificar-o-download).
3. Feche todas as instâncias do Overtime, inclusive na bandeja.
4. Execute o instalador ou extraia todo o ZIP em uma pasta e abra Overtime.exe.

A instalação é feita para o usuário atual, sem exigir elevação. Os pacotes não possuem assinatura digital; não ignore alertas de segurança sem verificar a origem do arquivo.

## Primeiros passos

O motor inicia desligado. Na tela principal, escolha um perfil, confira os binds e as ações habilitadas. O botão **ON** ativa o motor; **OFF** desativa. Use somente em aplicativos ou ambientes que autorizam automação.

| Controle | Função |
|---|---|
| ON / OFF | Ativar ou desativar o motor |
| F6 | Parada de emergência |
| Barra invertida (\) | Atalho global de ativação/desativação, conforme o layout de teclado |
| — | Minimizar para a bandeja |
| Updates | Consultar novas versões |

Para encerrar, use o botão × ou a opção de saída na bandeja. Minimizar não significa encerrar. Desative o motor antes de deixar o computador.

## Perfis e ações

**General** é a base compartilhada. As ações habilitadas nele são combinadas com as do perfil selecionado. Quando um bind está habilitado nos dois, General tem prioridade. O General não pode ser excluído, mas suas ações podem ser editadas.

Use **New profile** para criar um perfil, **Edit actions** para editar e **Delete profile** para excluir um perfil que não seja General. A criação a partir de um perfil especial pode trazer uma cópia de suas ações; confira a lista antes de salvar.

Na tela principal, clique no bind de uma ação para capturar outra tecla ou botão do mouse; Esc cancela. A coluna ON define se a ação participa do perfil. F6 e o atalho global são reservados para controle do motor.

## Editor visual

- **New macro:** cria uma ação.
- **Set bind:** escolhe o gatilho.
- **While holding:** repete a sequência enquanto o gatilho estiver pressionado.
- **Hold key:** mantém uma única saída pressionada até soltar o gatilho.
- **Once:** executa a sequência uma vez por ativação.
- **+ Key / + Wait:** adiciona uma ação de tecla ou mouse, ou uma pausa após uma ação.
- **Edit / Duplicate / Delete:** modifica, duplica ou exclui o item selecionado.

Arraste os passos para reorganizá-los ou use Alt+Up / Alt+Down. Use nomes únicos e binds habilitados sem duplicatas dentro do perfil. O modo Hold aceita apenas uma saída e nenhuma pausa. Os waits são pausas mínimas, não garantias de precisão do Windows.

Clique em **Save profile** para confirmar ou **Cancel** para descartar alterações.

## Personalização

Abra **Appearance** para escolher uma cor de destaque, inserir um HEX claro, carregar ou remover um wallpaper, ajustar escurecimento e opacidade, salvar temas e configurar os sons de abertura/fechamento e ativação/desativação. Use **Save settings** para confirmar.

## Atualizações e backup

Updates consulta as releases oficiais; o download e a instalação são manuais. Feche o programa antes de atualizar. Faça backup de %LOCALAPPDATA%\Overtime antes de instalar outra versão. O instalador e o portátil compartilham essa pasta. A preservação das configurações em upgrades ainda está em validação.

## Uso responsável

O Overtime não garante compatibilidade com todos os aplicativos nem autorização pelas regras de serviços de terceiros. Respeite as regras do ambiente. Para interromper ações, use F6 ou OFF; em caso de falha, encerre o programa e verifique o estado das teclas.
