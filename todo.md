# Calculadora Avalon - TODO

## Fase 1: Schema e Backend (Persistência)
- [x] Criar schema de banco de dados (operações, histórico, configurações)
- [x] Implementar migrations SQL
- [x] Criar procedures tRPC para salvar/carregar operações
- [x] Criar procedures tRPC para salvar/carregar histórico diário
- [x] Criar procedures tRPC para salvar/carregar configurações

## Fase 2: Frontend - Componente Principal
- [x] Copiar Calculator.tsx do ZIP original
- [x] Integrar tRPC para carregar dados ao abrir
- [x] Integrar tRPC para salvar dados ao fechar/clique
- [x] Implementar auto-save periódico
- [x] Manter visual 100% igual ao original

## Fase 3: Notificações e Áudio
- [x] Implementar Web Speech API em pt-BR
- [x] Notificações para Win/Loss/Stop Win/Stop Loss
- [x] Valores em extenso (numeroEmExtenso)
- [x] Notificação centralizada de Stop Win/Loss com Meta Manual e Stop Loss Manual
- [x] Remover notificação legada de "META DE ACERTOS ATINGIDA" (3 wins)
- [x] Testes para notificação com valores manuais (25 testes passando)
- [x] CORREÇÃO: Remover stopWinAtingido/stopLossAtingido da lista de dependências do useEffect para evitar condição de corrida
- [x] CORREÇÃO: Notificação agora dispara na 3ª bolinha verde (quando lucro atinge Meta Manual) e não apenas ao marcar todas as bolinhas
- [x] CORREÇÃO: Desativar conexão de Meta Diária com Capital Inicial - Stop Win responde APENAS a "Meta Manual (R$)"
- [x] CORREÇÃO: Desativar conexão de Stop Loss com Capital Inicial - Stop Loss responde APENAS a "Stop Loss Manual (R$)"
- [x] CORREÇÃO: Remover abas "Meta Atingida ✅" e "Stop Loss Atingido ⚠️" das abas inferiores
- [x] MELHORIA: "Valor Restante para Meta" mostra "Meta Atingida ✅" quando atinge R$ 0.00
- [x] MELHORIA: "Valor Restante para Stop Loss" mostra "Stop Loss Atingido ⚠️" em vermelho quando atinge R$ 0.00
- [x] MELHORIA: Meta Diária começa a contar APENAS após primeiro WIN (0% concluído enquanto não marca win)
- [x] MELHORIA: Stop Loss Diário começa a contar APENAS após primeiro LOSS (0% atingido enquanto não marca loss)
- [x] BUG FIX: Stop Loss agora dispara APENAS com perda (lucroBruto < 0), nunca com lucro
- [x] BUG FIX: "Valor Restante para Stop Loss" mostra R$ 0.00 quando há lucro (não mostra mais "Stop Loss Atingido" com lucro)
- [x] BUG FIX: Notificação de Stop Loss não dispara mais quando você ganha dinheiro
- [x] BUG FIX: Remover aba legada "⚠️ STOP LOSS ATINGIDO! 4 / 3 Losses" que estava bloqueando notificações de Win/Loss
- [x] BUG FIX: Notificações de Win/Loss individual agora aparecem corretamente no centro da tela
- [x] BUG FIX FINAL: Remover verificação legada que bloqueava notificações na 3ª bolinha (metaAcertos === 3 / stopLoss === 3)
- [x] BUG FIX FINAL: Notificações de Win/Loss agora funcionam para TODAS as bolinhas, inclusive a 3ª, 4ª, 5ª e 6ª
- [x] FEATURE: Botão de toggle para ligar/desligar áudios de Win/Loss e Stop Win/Stop Loss
- [x] FEATURE: Preferência de áudio salva no localStorage (persiste ao fechar/abrir a calculadora)
- [x] UI: Movido botão de áudio para cima das bolinhas (canto direito)
- [x] UI: Alterado título de cima para "📊 Painel de Performance"
- [x] UI: Alterado título das bolinhas para "🎯 Controle de W/L"
- [x] UI: Movido botão "🗑️ Limpar Resultados" para abaixo das bolinhas (canto direito)

## Fase 4: Dashboards e Gráficos
- [x] Dashboard Diário (resumo do dia)
- [x] Dashboard Mensal (acumulado do mês)
- [x] Gráficos com Recharts (Win/Loss, Lucro, Taxa Acerto)
- [x] Estatísticas por período (7, 14, 21 dias)

## Fase 5: Histórico e Exportação
- [x] Tabela de histórico de operações (persistida)
- [x] Tabela de histórico diário (persistida)
- [x] Botão Exportar Backup JSON
- [x] Botão Importar Backup JSON

## Fase 6: Testes e Validação
- [x] Testar salvar dados (25 testes passando)
- [x] Testar carregar dados após reabrir
- [x] Testar reset com confirmação
- [x] Testar export/import
- [x] Testar responsividade (mobile/PC)
- [x] Testar sem travamentos ou perda de dados
- [x] Testar notificação de Stop Win na 3ª bolinha (quando lucro atinge Meta Manual)
- [x] Testar que Meta Manual não é afetada por mudanças no Capital Inicial
- [x] Testar que Stop Loss Manual não é afetado por mudanças no Capital Inicial

## Fase 7: Persistência com LocalStorage (Excel-like)
- [x] Criar utilitários de LocalStorage com versionamento
- [x] Implementar salvamento automático em LocalStorage
- [x] Implementar carregamento automático ao abrir
- [x] Criar função de Exportar Backup (.json)
- [x] Criar função de Importar Backup (.json)
- [x] Adicionar tratamento de erros e validação
- [x] Testes vitest para persistência
- [x] Validação final e entrega

## Fase 8: Publicação
- [x] Criar checkpoint final
- [x] Entregar aplicação funcional

## Fase 9: Correção - Diário Operacional
- [x] Criar state diarioCompleto para armazenar DATA, ANÁLISE e ATIVOS
- [x] Conectar onChange nos campos de ANÁLISE DAS OPERAÇÕES
- [x] Conectar onChange nos campos de ATIVOS OPERADOS
- [x] Adicionar diarioCompleto ao salvamento automático em localStorage
- [x] Adicionar carregamento de diarioCompleto ao abrir a página
- [x] Testar persistência - 25/25 testes passando
- [x] Validar que nenhuma funcionalidade foi afetada

## Fase 10: Correção - Persistência de dataPorLinha
- [x] Adicionar dataPorLinha ao salvamento automático em localStorage
- [x] Adicionar dataPorLinha à lista de dependências do useEffect
- [x] Adicionar carregamento de dataPorLinha ao abrir a página
- [x] Validar que DATA, QTD OP, QTD WIN, QTD LOSS persistem corretamente
- [x] Testar - 25/25 testes passando
- [x] Validar que nenhuma funcionalidade foi afetada

## Fase 11: Correção - Limpar Histórico
- [x] Adicionar setDiarioCompleto({}) na função de Limpar Histórico
- [x] Garantir que ANÁLISE DAS OPERAÇÕES e ATIVOS OPERADOS sejam limpos
- [x] Testar - 25/25 testes passando
- [x] Validar que todas as colunas são limpas corretamente
