# Prompt — Claude no Chrome: mapeamento do Mega (somente leitura)

> **Antes de colar:** abra o Mega no Chrome e **faça os 2 logins você mesma**. Não coloque senha neste prompt.
> Depois abra a extensão Claude, cole o texto abaixo e troque os campos entre [colchetes].

---

Você vai me ajudar a mapear o ERP Mega (Senior), que já está aberto e logado nesta aba. O objetivo é levantar as informações que eu preciso para uma automação de **solicitação de material** e **aviso de recebimento**.

## REGRAS (obrigatórias)
1. **SOMENTE LEITURA.** Não clique em Salvar, Gravar, Incluir, Confirmar, Aprovar, Excluir, Cancelar, Enviar ou Atender. Não altere nenhum campo de nenhum registro existente.
2. Se precisar abrir uma tela de inclusão para ver os campos, **apenas observe e saia pelo botão Fechar/Voltar/Esc, sem salvar**. Se aparecer "Deseja salvar?", responda **Não**.
3. Pode usar: menus, filtros, pesquisas, abrir registros para visualizar, rolar listas e o botão **Exportar/Excel/Imprimir**.
4. **Não registre, não copie e não repita senhas** nem dados de login.
5. Se a sessão cair ou pedir login de novo, **pare e me avise**. Não tente logar.
6. Se ficar em dúvida se um clique altera algo, **não clique**: me pergunte.
7. Se uma lista tiver mais de 50 linhas, use o botão Exportar (Excel) se existir. Se não existir, traga as 50 primeiras e me diga o total.

## MINHAS OBRAS
[Liste aqui os nomes das obras, ex.: Boulevard Felice, Fontana Di Trevi, Fontana Maggiore]

## O QUE LEVANTAR

### 1. Ambiente
- Nome/versão do sistema que aparece na tela, empresa e filial selecionadas, meu usuário (só o nome, sem senha).
- Endereço (URL) da página do Mega, sem dados de login.

### 2. Obras
Para cada obra: código, nome, empresa/filial, centro de custo, almoxarifado/local de entrega e status.

### 3. EAP / etapas do orçamento
Para cada obra: código e descrição de cada etapa/serviço/subetapa (estrutura completa, em níveis), unidade e, se aparecer, saldo orçado × realizado.
Indique o caminho do menu onde encontrou.

### 4. Solicitação de material — como funciona
- Caminho do menu (no ERP e, se existir, no **Portal de Obras → Suprimentos → Solicitação de Material**).
- Campos da tela de inclusão: nome, se é obrigatório, valor padrão, e de onde vem a lista (ex.: etapa, aplicação, almoxarifado, prazo, urgência, observação).
- Valores possíveis de **Aplicação** (indique quais movimentam estoque, se a tela mostrar).
- Status possíveis da solicitação (ex.: digitada, aprovada, atendida, cancelada) e qual etapa permite alterar.
- Fluxo de aprovação: quem aprova, se aparecer.

### 5. Solicitações recentes (para aprender o padrão)
As últimas 20 solicitações das minhas obras: número, data, obra, etapa, itens (código, descrição, unidade, quantidade), aplicação, status e se virou pedido.

### 6. Insumos que eu mais uso
A partir das solicitações dos últimos 6 meses, a lista dos insumos mais solicitados: código, descrição completa, unidade e quantas vezes apareceu.
Procure também no cadastro e traga código + descrição + unidade destes: desengripante/lubrificante spray, cimento, areia, brita, disco de corte, luva, [outros que você quiser].

### 7. Aviso de recebimento — como funciona
- Caminho do menu.
- Passo a passo para fazer um aviso a partir de um pedido de compra (só descreva os passos, **sem salvar**).
- Campos obrigatórios, como vincular o pedido, como registrar recebimento parcial e divergência.
- Lista dos pedidos **pendentes de recebimento** das minhas obras: pedido, fornecedor, item, quantidade pedida × recebida, previsão de entrega.

### 8. Telas de consulta úteis
Caminhos de menu para: acompanhamento/follow-up de solicitações, consulta de pedidos, consulta de estoque por obra.

## FORMATO DA RESPOSTA
- Em português, organizado nas seções 1 a 8 acima, com **tabelas em Markdown**.
- Para cada seção, informe o **caminho do menu** usado.
- No fim, uma seção **"Não encontrei / dúvidas"** com o que ficou faltando.
- Liste os arquivos exportados (nome do arquivo e o que contém).
- Confirme no final: "Nenhum registro foi alterado ou salvo."
