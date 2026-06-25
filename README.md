# Sistema de Gestão de E-commerce Automotivo (MVP)

Este é um MVP funcional desenvolvido para automatizar as operações de um e-commerce de peças automotivas integrado ao Mercado Livre.

## 🛠️ Tecnologias Utilizadas

*   **Linguagem:** Python 3.11+
*   **Interface:** Streamlit (Simples, rápida e voltada para dados)
*   **Banco de Dados:** SQLite (Leve, sem necessidade de servidor)
*   **Processamento de Dados:** Pandas (Ideal para planilhas Excel e CSV)
*   **Integração:** API Oficial do Mercado Livre (OAuth 2.0)

## 📦 Estrutura do Projeto

```text
ecommerce_automotivo/
├── app.py                      # Arquivo principal da interface Streamlit
├── requirements.txt            # Dependências do projeto
├── .env.example                # Exemplo de variáveis de ambiente
├── data/                       # Pasta onde o banco de dados SQLite é salvo
├── backups/                    # Pasta para backups do banco de dados
├── docs/                       # Documentação e diagramas
└── src/                        # Código-fonte dos módulos
    ├── database.py             # Conexão e criação do banco de dados
    ├── modules/                # Módulos de negócio
    │   ├── consolidacao_skus.py # Processo Auxiliar 1
    │   ├── gerador_conteudo.py  # Processo Auxiliar 2
    │   ├── precificacao.py      # Processo Auxiliar 3
    │   └── mercadolivre.py      # Processo Integrado (API ML)
    └── tests/                  # Testes automatizados e dados fictícios
```

## 🚀 Como Instalar e Rodar

1.  **Pré-requisitos:** Certifique-se de ter o Python 3.9 ou superior instalado.
2.  **Instalar dependências:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Configurar Variáveis de Ambiente:**
    *   Copie o arquivo `.env.example` para `.env`
    *   Preencha com suas chaves reais do Mercado Livre (App ID, Secret).
4.  **Gerar Dados de Teste (Opcional, mas recomendado para o MVP):**
    ```bash
    python src/tests/dados_ficticios.py
    ```
    *Isso criará 10 SKUs, compatibilidades, usuários e regras de precificação para você testar a interface imediatamente.*
5.  **Rodar a Interface:**
    ```bash
    streamlit run app.py
    ```
6.  **Acessar:** Abra o navegador no endereço `http://localhost:8501`.

## 📋 Como Usar o Sistema (Fluxo de Trabalho)

O sistema foi desenhado para seguir um fluxo lógico e seguro:

1.  **Importar Planilhas:** Vá em "Importar Planilhas", faça o upload do Excel do seu fornecedor, mapeie as colunas (ex: "Código Fornecedor" -> "sku_fornecedor") e importe. O sistema cria a "Fonte Única da Verdade".
2.  **Processar Lote:** Agrupe os SKUs importados em um Lote de trabalho e defina quem é o responsável pela produção e quem fará a revisão.
3.  **Precificação:** Vá em "Precificação", selecione o SKU, aplique uma regra (ex: "Clássico 13%") e insira o preço. O sistema alerta se a margem for negativa.
4.  **Títulos e Descrição:** Com os dados técnicos já consolidados, clique em "Gerar Títulos" e "Gerar Descrição". A IA organizará os dados em textos otimizados para o Mercado Livre. Salve o conteúdo.
5.  **Revisão Cruzada:** O revisor acessa a aba "Revisão", confere o título, preço e margem, e clica em "Aprovar". Só então o SKU fica "Pronto para publicar".
6.  **Mercado Livre (Auditoria):** Na aba "Mercado Livre", você pode sincronizar os anúncios reais da sua conta e rodar uma "Auditoria". O sistema comparará o que está no ML com a sua base interna e apontará divergências (ex: preço diferente, estoque errado) ou duplicidades.

## ⚠️ Limitações Técnicas do MVP e Regras de Segurança

*   **Modo Seguro (Read-Only no ML):** Este MVP **não publica, não pausa e não altera** anúncios no Mercado Livre automaticamente. Ele apenas consulta, importa, compara e sugere ações. Isso garante que nenhum anúncio seja estragado durante a fase de testes.
*   **Limites da API:** O Mercado Livre limita a 1500 requisições por minuto. O módulo de importação respeita paginação, mas importações de contas gigantes (50.000+ anúncios) podem levar alguns minutos.
*   **Banco de Dados:** O SQLite é excelente para MVPs e operações com até ~5 pessoas simultâneas. Para operações maiores no futuro, recomenda-se migrar para PostgreSQL.
*   **Autenticação ML:** O token do Mercado Livre expira a cada 6 horas. O sistema gerencia o *refresh token* automaticamente, mas se a conta ficar inativa por muito tempo, pode ser necessário reautorizar o App.

## 📈 Plano de Evolução (Próximos Passos)

1.  **Fase 2:** Implementar os botões de ação real (POST/PUT) para publicar e atualizar anúncios diretamente pelo sistema, após a aprovação humana.
2.  **Integração de Imagens:** Módulo para renomear, redimensionar e fazer upload de fotos para um servidor S3, vinculando-as aos SKUs.
3.  **Gestão de Estoque:** Abater estoque automaticamente quando uma venda ocorrer (via Webhooks do Mercado Livre).
4.  **Integração com ERP:** Exportar pedidos aprovados diretamente para o sistema de faturamento (Bling, Tiny, etc.).
