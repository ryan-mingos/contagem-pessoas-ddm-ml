# Identificação, Rastreamento e Contagem de Pessoas via YOLOv8m e ByteTrack com Ajuste Paramétrico do Limiar de Confiança

**Aluno:** Ryan Domingos  
**Disciplina:** Data Driven Models e Machine Learning  
**Data:** Julho de 2026  

---

## 📌 Descrição do Projeto

Este repositório contém o código-fonte e a documentação técnica do projeto final da disciplina. O trabalho desenvolve um pipeline de visão computacional voltado para a contagem quantitativa e o rastreamento temporal estável de indivíduos em ambientes monitorados.

O pipeline combina o modelo de detecção espacial **YOLOv8m** com o algoritmo de rastreamento temporal **ByteTrack** (baseado em Filtros de Kalman e otimização linear). O hiperparâmetro do limiar de confiança foi calibrado via varredura paramétrica linear sobre um conjunto de estresse de imagens de fontes públicas, identificando o valor ótimo em **0.73** para a minimização do Erro Médio Absoluto (MAE).

---

## 📁 Estrutura do Repositório

* `notebook/`: Contém o notebook Python (`.ipynb`) com o pipeline completo de execução.
* `docs/`: Relatório técnico final em formato PDF compilado via LaTeX.
* `media/`: Imagens do gráfico de erro (MAE) e exemplos de vídeo.
* `requirements.txt`: Dependências Python do projeto.

---

## 🛠️ Instruções de Instalação e Execução

### Execução no Google Colab (Recomendado)

1. Acesse o arquivo de notebook na pasta `notebook/Identificacao_Rastreamento_Pedestres.ipynb`.
2. Abra o arquivo no **Google Colab**.
3. Ative o suporte a GPU:
   * Acesse: `Ambiente de Execução` > `Alterar tipo de ambiente de execução` > Selecione **T4 GPU**.
4. Execute as células sequencialmente (`Shift + Enter`):
   * **Célula 1:** Instala as dependências (`ultralytics`, `lapx`, etc.), cria diretórios locais e efetua o download do conjunto de validação.
   * **Célula 2:** Executa a varredura paramétrica linear sobre o limiar de confiança no intervalo de $0.15 \le \theta \le 0.85$.
   * **Célula 3:** Renderiza o gráfico da curva do Erro Médio Absoluto (MAE) por categoria e indica o limiar ótimo ($0.73$).
   * **Células 4 e 5:** Interface interativa para upload e processamento de novas imagens ou vídeos com rastreamento temporal.

---

## 📊 Reprodução dos Resultados do Relatório

1. **Varredura Paramétrica (MAE):**
   * A execução das **Células 1, 2 e 3** do notebook processa o conjunto de teste e gera a curva de erro, demonstrando o ponto de mínimo global do MAE em $\theta = 0.73$.

2. **Processamento de Vídeo e Rastreamento Temporal:**
   * Execute a **Célula 5** para chamar a função `identificar_pessoas()`.
   * Selecione a opção `2` (Vídeo).
   * Faça o upload de um arquivo de vídeo de teste.
   * O pipeline aplicará a inferência calibrada com $\theta = 0.73$ e ByteTrack, compactando a saída em **H.264** e exibindo o player HTML5 na tela.

---

## 📹 Vídeo de Demonstração e Documentação

* **Relatório Técnico (PDF):** Disponível na pasta `docs/Relatorio_Contagem_Pedestres.pdf`.
* **Vídeo de Demonstração:** [https://drive.google.com/file/d/1n8N_yb4LGcdzscKEo8blCIoeKvWTWIrc/view?usp=sharing]