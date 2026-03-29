# Cont.IA - Wiki

## Introdução
O Cont.IA é um aplicativo de inventário patrimonial com apoio de Inteligência Artificial para identificação e classificação de itens a partir de imagens.

## Sobre

### O que é?
Sistema mobile para auditoria e controle de patrimônio.

### Por que?
Para reduzir tempo de inventário, melhorar padronização e dar rastreabilidade aos ativos.

### Como funciona?
1. Usuário captura imagem no app.
2. O app processa labels/objetos detectados.
3. Chama a Cloud Function `analyzeInventory`.
4. A função consulta a IA (Anthropic) com chave segura em Secret Manager.
5. Retorna JSON padronizado para exibição e registro.

## Setup e Configuração do Sistema
- Instalar Node.js e npm
- Instalar Firebase CLI
- Configurar Firebase (Auth, Firestore, Storage, Functions)
- Configurar secret `ANTHROPIC_API_KEY`
- Deploy da função `analyzeInventory`
- Rodar app com Expo (`npx expo start --tunnel`)

## Partes do sistema a desenvolver

### BD
- Modelagem de coleções no Firestore
- Regras de segurança
- Histórico de auditorias

### APP
- Captura de imagem
- Pipeline de reconhecimento
- Tela de resultados e histórico
- Tratamento de erros e estados de carregamento

### Servidor
- Firebase Functions (callable)
- Integração com IA
- Logs e monitoramento
- Controle de custo/abuso

## Desenvolvedores
- Juliana Pereira Bertoldo
- Welligton Paiva
