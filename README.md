# 📌 Automação de Alertas de Backups — n8n Workflow

## 📖 Visão Geral
Este workflow do n8n automatiza o monitoramento de backups no Microsoft Azure, abrangendo tanto os Recovery Services Vaults quanto os bancos de dados gerenciados pela Azure.
Ele coleta informações atualizadas, verifica datas e status dos backups, envia alertas automáticos via Telegram e sistema interno do cliente, e atualiza uma planilha com a data do último backup para cada item.

## 🎯 Objetivos
Monitorar automaticamente:
- Cofres do Azure Recovery Services Vaults.
- Bancos de dados gerenciados no Azure.
- Obter a data e status dos últimos backups de cada recurso.
- Enviar alertas imediatos para:
  - Telegram.
  - Sistema interno do cliente.
- Atualizar planilha de controle com as informações coletadas.

## 🔄 Fluxo Geral do Workflow
1. **Autenticação no Azure**
   - Obtém credenciais válidas para acesso à API do Azure Management.
2. **Listagem de Recursos**
   - Consulta todos os Recovery Services Vaults.
   - Consulta bancos de dados gerenciados.
3. **Coleta de Itens de Backup**
   - Monta URLs dinâmicas com base na região, ID de assinatura, resource group e nome do recurso.
   - Faz chamadas para APIs específicas de backup.
4. **Processamento e Validação dos Dados**
   - Extrai informações de data, status e tipo de cada backup.
   - Identifica recursos sem backup recente ou com falhas.
5. **Ações Automáticas**
   - Envio de alertas via Telegram (com informações detalhadas de cada recurso).
   - Integração com sistema interno para registro de falhas e notificações.
   - Atualização automática de planilha no Excel Online/SharePoint com a data e status de cada backup.
6. **Finalização e Registro**
   - Logs de execução mantidos no n8n para auditoria.

## 🛠️ Tecnologias e Integrações Utilizadas
- Microsoft Azure Management API (para listagem e verificação de backups)
- n8n Function Nodes (para processamento e montagem dinâmica das requisições)
- HTTP Request Nodes (para chamadas às APIs do Azure)
- Telegram Bot API (para envio de alertas instantâneos)
- Microsoft Excel Online (para atualização de planilhas de controle)
- Sistema interno do cliente (via API para notificações)

## 📊 Estrutura de Saída
Cada item monitorado retorna:

```json
{
  "nome": "vault929",
  "tipo": "Recovery Services Vault",
  "localizacao": "eastus2",
  "dataUltimoBackup": "2025-08-09T22:00:00Z",
  "status": "Sucesso",
  "detalhes": "Backup concluído sem erros."
}
```

## 🚀 Como Usar
1. Instale o n8n (Cloud ou Self-hosted).
2. Importe o arquivo .json do workflow.
3. Configure as credenciais:
   - Azure Management API.
   - Microsoft Excel OAuth2.
   - Telegram Bot API.
4. Ajuste variáveis:
   - IDs de grupos do Telegram.
   - Nome e localização da planilha.
   - Regiões e versões da API do Azure.
5. Ative o workflow.

## 📌 Observações
- Necessário garantir que o token do Azure esteja sempre válido (expira em horas).
- Caso queira adicionar novas regiões, atualizar o `apiVersionMap` no node de função responsável.
- O workflow foi projetado para execução agendada (ex.: diariamente às 08h).
