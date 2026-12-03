# Automação: Google Forms + Google Sheets + Gmail

Fluxo de automação desenvolvido no **Make** para capturar respostas de um formulário, armazená-las de forma organizada e enviar notificações automáticas por e-mail.

## ⚙️ Como funciona o fluxo

1. **Gatilho (Google Forms):** Monitora novas respostas enviadas no formulário.
2. **Registro (Google Sheets):** Adiciona automaticamente os dados da resposta como uma nova linha na planilha.
3. **Roteamento (Router):** Direciona o fluxo para as ações seguintes (permitindo expansão futura de novas rotas e filtros).
4. **Notificação (Gmail):** Envia um e-mail automático com os detalhes da resposta recebida.

## 🚀 Como usar este Blueprint

1. Baixe o arquivo `.json` disponível neste repositório.
2. Acesse sua conta no [Make](https://make.com) e crie um novo cenário
3. No menu inferior (três pontinhos `...`), clique em **Importar projeto** (*Import Blueprint*).
4. Selecione o arquivo `.json` baixado e configure suas conexões (Google Forms, Sheets e Gmail).
  
