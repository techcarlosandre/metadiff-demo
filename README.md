# 🚀 META DIFF
Plataforma analítica avançada e dashboard de inteligência competitiva para League of Legends, processando dados em tempo real a partir de web scraping de estatísticas globais e APIs de telemetria.

---

## 📷 Demonstração Visual e Acesso
> **Nota:** O código-fonte deste projeto é proprietário e mantido de forma privada. Esta página serve como vitrine técnica, demonstração de arquitetura e usabilidade.

*   🌐 **Acesse a aplicação rodando:** [Clique aqui para acessar o Deploy Ativo](LINK_AQUI)

---

## ✨ Funcionalidades Principais
*   📊 **Analytics de Campeões e Matchups** — Análise aprofundada de taxas de vitória, banimentos, itens ótimos e matchups diretos em cada rota do mapa.
*   🔍 **Extração de Dados em Tempo Real (Scraping)** — Motor interno que captura dados de plataformas globais para manter o meta-game atualizado a cada patch.
*   📈 **Diferencial de Telemetria (Diff Analytics)** — Painel focado em analisar e comparar o delta de ouro, XP e visão minuto a minuto entre jogadores da rota.

## 🛠️ Stack Tecnológica & Arquitetura
*   **Frontend:** Next.js 16 (App Router), React 19, TailwindCSS v4, Lucide Icons, TypeScript.
*   **Backend & APIs:** Cheerio (motor de crawling/scraping no Node.js), integrações de APIs REST e funções do Supabase.
*   **Banco de Dados & Persistência:** Supabase / PostgreSQL (utilizado para cache de dados do meta-game de Lol e persistência de estatísticas processadas).

## 🏗️ Diferenciais Técnicos Aplicados
*   **Mecanismo de Web Scraping Otimizado:** Uso de seletores rápidos com **Cheerio** rodando em Serverless Functions do Next.js, permitindo capturar dados estatísticos complexos de Lol com consumo mínimo de recursos de CPU.
*   **Camada de Caching Inteligente no Supabase:** Estruturação de tabelas e queries relacionais no Supabase/PostgreSQL com cache temporário (TTL) para evitar requisições repetidas aos sites de origem, garantindo tempos de resposta inferiores a 150ms.
*   **Layout Temático de Alta Fidelidade (Gamer UI):** UI sombria de alta fidelidade visual imergindo no ecossistema do eSports, otimizada para legibilidade rápida de estatísticas densas.
