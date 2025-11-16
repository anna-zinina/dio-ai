# 📚 Resumo de Conhecimento para a Prova (AI-900: Conceitos Básicos de IA do Azure)
---

## Visão Geral da IA e Fundamentos

### 1. Conceitos Fundamentais de IA

* **Inteligência Artificial (IA):** Capacidade de um sistema de computador de **realizar tarefas normalmente associadas à inteligência humana** usando Aprendizado de Máquina. O objetivo principal é **prever resultados e reconhecer padrões** com base em dados históricos.
* **Funções da IA:** Prever resultados, reconhecer padrões, extrair informações para conhecimento, compreender a linguagem e interpretar informações visuais.

### 2. Cargas de Trabalho Comuns de IA

| Carga de Trabalho | Conceito Principal |
| :--- | :--- |
| **Machine Learning (ML)** | Modelos **preditivos** baseados em dados e estatísticas. |
| **Visão Computacional** | Interpretação do mundo visual (câmeras, vídeos, imagens). |
| **Processamento de Linguagem Natural (PLN)** | Interpretação e resposta a linguagem escrita ou falada. |
| **Mineração de Conhecimento** | Extração de informações de dados não estruturados para criar um **armazenamento de conhecimento pesquisável** usando Cognitive Search (Ingerir, Enriquecer e Explorar). |
| **IA Generativa** | Criação de **conteúdo original** (linguagem, imagem, código). |

### 3. Princípios de IA Responsável (Observação Importante)

São cruciais para mitigar riscos e garantir a ética:

* **Imparcialidade:** Evitar preconceitos nos dados de treinamento que levem a resultados discriminatórios.
* **Confiabilidade e Segurança:** O sistema deve operar de forma segura, minimizando danos por erros.
* **Privacidade e Segurança:** Proteção e armazenamento seguro de dados confidenciais.
* **Inclusão:** As soluções devem funcionar para todos, incluindo usuários com deficiência.
* **Transparência:** As decisões da IA devem ser compreensíveis.
* **Responsabilidade:** Definir a responsabilidade pelas decisões tomadas com base na IA.

### 4. Fundamentos do Aprendizado de Máquina (ML)

* **Aprendizado Profundo (Deep Learning):** Baseado em **Redes Neurais Artificiais**.
* **Azure Machine Learning:** Plataforma em nuvem para **treinar, validar, registrar, implantar e monitorar** modelos de ML.
* **Serviços de IA do Azure (Azure AI Services):** Consumidos por aplicativos via **endpoint REST** e uma **chave de autenticação**.

---

## Processamento de Linguagem Natural (PLN)

### 1. Capacidades Principais (Serviço de Linguagem de IA do Azure)

| Capacidade | Objetivo |
| :--- | :--- |
| **Análise de Sentimento** | Determina a opinião do texto (positivo, negativo, neutro) e fornece uma **pontuação de sentimento**. |
| **Extração de Frases-Chave** | Identifica os principais pontos de discussão. |
| **Detecção de Entidade Nomeada (NER)** | Identifica referências a entidades (pessoas, locais, datas, etc.). |
| **Detecção de PII e PHI** | Identifica **Informações de Identificação Pessoal** e **Informações de Saúde Protegidas**. |

### 2. IA Conversacional e Fala

* **Resposta a Perguntas (QnA/Question Answering):** Cria uma base de conhecimento de pares de perguntas e respostas.
* **Serviço de Bot do Azure:** Plataforma para **desenvolvimento e gerenciamento de bots**.
* **Fala para Texto:** Transcreve a fala audível (áudio) em texto.
* **Texto para Fala:** Converte texto em áudio de som natural.

---

## IA Generativa

### 1. Conceitos Básicos de IA Generativa

* **IA Generativa:** Cria **conteúdo original** (linguagem, imagem, código).
* **Modelos de Linguagem Grandes (LLMs):** Tipo especializado de modelo de ML que alimenta a IA Generativa, usado para **geração de nova linguagem natural**.
* **Arquitetura Transformadora:**
    * **Tokenização:** Texto decomposto em **tokens** numéricos.
    * **Inserções (Embeddings):** Vetores que capturam relações semânticas entre os tokens.
    * **Atenção (Attention):** Técnica que mede a força das relações entre os tokens.

### 2. Engenharia de Prompt (Técnicas-Chave)

* **Linguagem Direta:** Ser explícito sobre o que é desejado.
* **Mensagens do Sistema:** Descrever como o modelo deve se comportar (persona).
* **Fornecer Exemplos (Few-Shot Learning):** Usar exemplos para guiar a resposta do modelo.
* **Dados Básicos (Grounding Data):** Incluir dados de contexto no prompt para fundamentar a resposta.

### 3. Serviço Azure OpenAI

* **Propósito:** Solução em nuvem para **implantar, personalizar e hospedar LLMs** (GPT-4, GPT-3.5, DALL-E).
* **DALL-E:** Modelo usado para geração, edição e criação de variações de **imagens**.

---

## ➕ Complemento Essencial (Foco em Governança e Fundamentos)

### 1. Detalhe das Quatro Fases da IA Responsável

As quatro fases do processo para desenvolver e implementar um plano de IA Responsável são:

1.  **Identificar:** **Identificar** os riscos potenciais e preocupações éticas.
2.  **Medir:** **Medir** a prevalência e o impacto desses riscos.
3.  **Mitigar:** **Mitigar** os riscos identificados usando filtros de conteúdo e ajustes de modelo.
4.  **Operar:** **Operar** o sistema de IA com monitoramento contínuo das salvaguardas.

### 2. Tipos de Aprendizado de Máquina (ML)

| Tipo de ML | Dados de Treinamento | Uso Principal |
| :--- | :--- | :--- |
| **Supervisionado** | **Dados rotulados** (entrada + saída esperada) | Regressão (previsão de valores) e Classificação. |
| **Não Supervisionado** | **Dados não rotulados** | Agrupamento (Clustering) e Detecção de anomalias. |
| **Por Reforço** | Interação com um ambiente para maximizar uma **recompensa** | Robótica, jogos e sistemas autônomos. |
