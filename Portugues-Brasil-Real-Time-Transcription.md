# Transcrição em tempo real

A Transcrição em Tempo Real mostra o texto reconhecido abaixo do indicador de gravação enquanto uma gravação ainda está em andamento. Ative-o em **Configurações → Transcrição em tempo real** e escolha exatamente um modo.

## Bloquear Transcrição

A Transcrição em Bloco reutiliza o modelo Whisper ou Parakeet principal selecionado. Durante a gravação, ele transcreve janelas de áudio sobrepostas, mescla palavras reconhecidas por seus carimbos de data e hora e trata o texto como estável depois de permanecer consistente. Quando a gravação termina, o Voice2Win adiciona a cauda faltante ou executa uma transcrição substituta completa se forem detectadas lacunas.

Vantagens:

- Usa o mesmo modelo de transcrição principal e seleção de idioma da transcrição final.
- Torna os ditados longos utilizáveis ​​mais cedo, sem carregar um reconhecedor de streaming separado.
- Pode executar verificações adicionais deslocadas em torno dos limites das frases para reparar resultados de bloqueio anteriores.

Requisitos e compensações:

- Destinado à aceleração da placa gráfica e pode estar indisponível quando a transcrição de áudio é atribuída ao processador principal.
- Requer memória gráfica suficiente para o modelo selecionado e trabalho sobreposto.
- Janelas mais frequentes ou maiores aumentam o uso da computação.

### Bloquear configurações

| Configuração | Padrão | Efeito |
| --- | ---: | --- |
| Tamanho da janela | 10 segundos | Duração máxima de áudio vista por uma execução do modelo principal. Janelas maiores adicionam contexto, mas demoram mais. |
| Intervalo de salto | 3 segundos | Tempo entre novos instantâneos. Valores menores são atualizados com mais frequência e iniciam mais trabalho. |
| Sobreposição/contexto | 20 segundos | Áudio anterior incluído novamente para contexto e fusão. |
| Atraso de estabilidade | 6 segundos | Quanto tempo o novo texto deve permanecer inalterado antes de se tornar estável. |
| Prazo durante o silêncio | 1000 milissegundos | Aceita texto estável pendente após este período sem fala detectada. |
| Verificações adicionais dos limites das frases | 2 | Verificações extras deslocadas por limite de frase; zero desativa as execuções extras. |
| Fator de mudança | 20 por cento | Controla até que ponto as janelas de frases extras são deslocadas. |

Use **Restore Defaults** se o ajuste manual tornar a saída mais lenta ou menos estável.

## Transcrição de fluxo

A Transcrição de Fluxo executa um reconhecedor online Sherpa-ONNX separado em paralelo com a gravação. Produz frases provisórias muito iniciais, que o modelo de transcrição principal refina em grupos sobrepostos.

Vantagens:

- Resultados provisórios visíveis mais antigos.
- Pode ser executado no processador principal ou, no Windows, com aceleração de placa gráfica DirectML.

Compensações:

- Suporta apenas idiomas para os quais existe um modelo de fluxo no catálogo atual.
- O reconhecimento provisório bruto pode ser mais grosseiro do que o resultado final do modelo principal.
- Baixa e armazena em cache um modelo adicional para cada idioma selecionado ou variante de modelo.

### Configurações de transmissão

- **Ambiente de execução** — escolha o processador principal para compatibilidade ou uma placa gráfica Windows para velocidade.
- **Modelo de streaming de áudio** — **Mais rápido** minimiza a latência e o tempo de carregamento; **Mais preciso, mas mais lento** gasta mais computação para qualidade de reconhecimento.
- **Número de sentenças refinadas juntas** — controla a janela de refinamento do modelo principal sobreposto de 1 a 8 sentenças; o padrão é 2.
- **Modelos de streaming de áudio carregados** — lista os modelos armazenados em cache e permite a exclusão. Um modelo excluído é baixado novamente quando necessário.

## Configuração de exibição compartilhada

**A altura máxima do texto abaixo do indicador de gravação** limita o texto em tempo real a 10–90 por cento da altura da tela; o padrão é 50 por cento. O texto mais longo permanece rolável e segue o resultado mais recente até você rolar para cima manualmente.

## Qual modo devo escolher?

- Escolha **Bloquear Transcrição** quando quiser o comportamento do modelo principal e tiver desempenho e memória de placa gráfica suficientes.
- Escolha **Transcrição de transmissão** quando o texto provisório mais cedo possível for importante e seu idioma for compatível.
- Desative a transcrição em tempo real quando preferir o pipeline mais simples e precisar apenas do resultado final após a gravação.

