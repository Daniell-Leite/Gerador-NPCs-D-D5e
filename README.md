# Gerador-NPCs-D&D5e

Um programa desenvolvido em **Python** que utiliza as tabelas de **D&D 5e** para gerar **PDMs (Personagens do Mestre / NPCs)** de forma aleatória, agilizando a criação de personagens durante a preparação ou no meio da sessão.

Atualmente o projeto funciona no terminal com foco em D&D 5e, mas a ideia para o futuro é torná-lo **personalizável**, expandi-lo para **outros sistemas de RPG** e transformá-lo em uma **aplicação web (site)**.

## O que é gerado atualmente
Ao executar o gerador, é exibida uma ficha completa com:
- **Características Físicas e Habilidades:** Aparência, Habilidade Alta, Habilidade Baixa e Dom / Talento.
- **Personalidade e Interação:** Tendência, Maneirismo, Traço de Interação e um Ideal compatível com a tendência sorteada.
- **História e Motivação:** Vínculo(s) (com chance de 1 em 10 de gerar dois vínculos diferentes) e Defeito / Segredo.

## Para usar o programa

### Pré-requisitos
- Ter o **Python 3** instalado (não é necessário instalar bibliotecas externas).

### Passo a passo
1. Clone ou baixe este repositório.
2. Abra o terminal na pasta do projeto (`Gerador-NPCs-D&D5e`).
3. Execute o gerador principal:
   ```bash
   python Gerador.py
   ```
4. A ficha do PDM será exibida automaticamente no terminal. Para gerar um novo personagem, basta rodar o comando novamente.

### Script auxiliar
- `Sorteio.py`: script simples para sortear um número aleatório de 1 a 20 (simulando um d20):
  ```bash
  python Sorteio.py
  ```
