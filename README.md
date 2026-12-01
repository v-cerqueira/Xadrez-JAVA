# Xadrez em Java

Jogo de xadrez com interface Swing, organização MVC e implementações de busca para jogar contra o computador.

**Área:** Java, orientação a objetos e inteligência artificial clássica.

## Recursos documentados

- Tabuleiro gráfico, seleção de peças e indicação de movimentos.
- Histórico de jogadas e identificação de xeque.
- Implementações de IA em `ChessAI`, `IASuprema` e `IANivel8`.
- Busca Minimax e Negamax com quiescência, conforme a documentação do projeto.

A implementação completa das regras e a força das IAs precisam de testes específicos; não há benchmark apresentado neste README.

## Tecnologias

Java 11, Swing e Maven. O `pom.xml` também declara dependências de Deeplearning4j e ND4J; sua presença não comprova uso de um modelo treinado no jogo.

## Como executar

Requer JDK 11 ou superior, Maven e ambiente gráfico.

```bash
mvn clean package
java -jar target/jogo-xadrez-1.0.0.jar
```

A classe de entrada configurada no build é `view.ChessGUI`. Também há scripts `run.bat` e `run.sh` na raiz.

## Organização do código

| Caminho | Conteúdo |
| --- | --- |
| `src/main/java/model/` | Tabuleiro, jogo, movimentos e algoritmos de IA |
| `src/main/java/model/pieces/` | Tipos de peças |
| `src/main/java/view/` | Interface Swing e imagens |
| `img peças/` | Recursos visuais |
| `pom.xml` | Configuração Maven |

## Prévia

![Tabuleiro do jogo](https://github.com/user-attachments/assets/1a56a2e2-62fb-4a91-a300-2ec2fef29af8)

## Próximas melhorias

- Testes de movimentos especiais e finais de partida.
- Comparação reproduzível entre os algoritmos de busca.
- Salvar e carregar partidas.

A documentação foi reorganizada a partir dos arquivos; compilação e execução não foram realizadas nesta revisão.

[Explorar outros projetos](https://github.com/v-cerqueira/vcerqueira/blob/main/PORTFOLIO.md)
