# Aprimoramento de IA

O aprimoramento da inteligência artificial (IA) usa um modelo de idioma local para revisar o texto transcrito. Ele pode suavizar o fraseado, remover repetições que distraem, melhorar a legibilidade e seguir instruções personalizadas. Os modelos integrados são executados no seu computador; o texto não é enviado para um serviço em nuvem.

## Habilite e selecione um modelo

Abra a guia **Aprimoramento de IA** e ative o aprimoramento de IA. Selecione um modelo adequado à memória de sistema e memória gráfica disponíveis e faça o download. Voice2Win mostra se o modelo está disponível localmente, carregando, ativo ou em estado de erro.

Modelos menores e mais quantizados carregam mais rápido e usam menos memória. Modelos maiores e variantes de maior precisão podem produzir melhores resultados, mas precisam de mais memória e demoram mais. Se o Voice2Win avisar que os modelos de fala e IA selecionados estão próximos ou além da capacidade de memória gráfica, escolha um modelo menor ou atribua uma carga de trabalho ao processador principal.

## Aprimoramento padrão

A **Instrução Padrão (Prompt Padrão)** é executada automaticamente após o reconhecimento de fala normal quando está habilitada. Seu comportamento padrão é revisar a transcrição sem alterar seu significado e gerar apenas o texto final.

Se a instrução padrão estiver desativada, o ditado normal será inserido sem aprimoramento de IA.

## Instruções personalizadas de IA

Crie prompts adicionais para fluxos de trabalho especializados. Cada prompt pode ter:

- Um título.
- Um estado ativado ou desativado.
- Seu próprio atalho de teclado global.
- Texto de instrução enviado com a transcrição.
- Uma opção para copiar o texto selecionado atualmente na instrução.
- Texto de instrução separado antes e depois do conteúdo selecionado.

Pressionar um atalho de prompt personalizado registra a fala como um ditado normal e, em seguida, aplica esse prompt específico em vez do padrão. Os exemplos incluem resumir, alterar o tom, traduzir ou formatar uma nota ditada.

## Processamento e substituição de IA

Este fluxo de trabalho edita texto diretamente em outro aplicativo:

1. Selecione o texto editável no aplicativo de destino.
2. Pressione o atalho configurado **AI Processing and Replace**.
3. Fale uma instrução como “Traduzir para inglês” ou “Corrigir a ortografia”.
4. Voice2Win copia a seleção, envia o texto selecionado e as instruções faladas para o tempo de execução de IA configurado e substitui a seleção pelo resultado.

O aplicativo de destino deve suportar operações normais de copiar e colar. Não mova a seleção ou o cursor enquanto a operação estiver em execução. Se nenhuma seleção puder ser copiada, a instrução for muito curta ou o modelo não retornar nenhuma saída, o Voice2Win deixa o texto original inalterado e mostra uma mensagem indicadora.

## Parâmetros de aprimoramento de IA

Os padrões atendem à maioria dos usuários:

| Configuração | Padrão | Efeito |
| --- | ---: | --- |
| Tamanho do contexto | 4096 | Quantidade de texto que o modelo pode considerar de uma só vez. Valores mais altos precisam de mais memória. |
| Máximo de tokens | 512 | Comprimento máximo de saída. Valores mais altos permitem resultados mais longos. |
| Temperatura | 0,2 | Valores mais baixos são mais contidos e consistentes; valores mais altos são mais criativos. |
| Duração mínima da transcrição | 20 caracteres | Gravações mais curtas ignoram o aprimoramento de IA. |
| Alerta do sistema | Função e regras integradas | Enviado antes das solicitações normais de aprimoramento. Um valor vazio não envia nenhum prompt do sistema. |

O prompt do sistema não se aplica aos modelos de processamento e substituição de IA porque eles já contêm instruções completas.

## Armazenamento e tempos de execução

Os modelos de IA normalmente usam a área de armazenamento do modelo. Você pode definir uma pasta alternativa do modelo AI, de preferência em outra unidade, e copiar os downloads existentes lá.

O AI Enhancement pode ser executado no processador principal, em uma placa gráfica compatível, Ollama, LM Studio ou em uma instância Voice2Win compartilhada. Consulte [Modelos e hardware de IA](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-AI-Models-and-Hardware).

