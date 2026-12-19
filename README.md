# Estudo de monitoramento de eventos de teclado com Python

> **Projeto educacional de cibersegurança e privacidade.** Esta documentação analisa um protótipo de *keylogger* , O objetivo é explicar programação orientada a eventos, manipulação de arquivos e os riscos de capturar entradas do teclado. **Não utilize este projeto para monitorar terceiros sem conhecimento e consentimento explícito.**

## 1. Visão geral

O protótipo utiliza Python e a biblioteca `pynput` para reagir a eventos de pressionamento de teclas. ele diferencia caracteres de algumas teclas especiais e registra representações dos eventos em um arquivo local chamado `log.txt`.

**Escopo** código de aproximadamente 38 linhas, com importação de `keyboard`, conjunto `IGNORAR`, função `on_press` e inicialização de `keyboard.Listener`.


## 2. Objetivos de aprendizagem

- Entender o modelo de programação orientada a eventos e as funções de *callback*.
- Reconhecer a diferença entre caracteres imprimíveis e teclas de controle.
- Estudar coleções do tipo `set` e testes de associação com `in`.
- Interpretar tratamento de exceções com `try` e `except AttributeError`.
- Compreender os modos de abertura de arquivos, Unicode e gerenciamento de recursos com `with`.
- Examinar o papel de um *listener* e de `join()` no ciclo de vida do programa.
- Refletir sobre consentimento, privacidade e publicação responsável de projetos de uso duplo.

## 3. Componentes analisados

### 3.1. Importação da biblioteca (linha 1)

`from pynput import keyboard` disponibiliza a interface usada no protótipo para representar teclas e observar eventos de teclado. O código usa, entre outros, objetos `keyboard.Key` e `keyboard.Listener`.

### 3.2. Conjunto de teclas ignoradas (linhas 3 a 12)

A constante `IGNORAR` agrupa teclas modificadoras que o autor optou por não representar separadamente no arquivo: variantes de Shift, Ctrl e Alt, além de Caps Lock e `cmd`. A estrutura é um `set`, adequada a testes de pertencimento.

**Observação:** ignorar o registro isolado de uma tecla modificadora não significa impedir a captura de outros eventos enquanto ela está pressionada.

### 3.3. Callback de pressionamento (linhas 15 a 34)

A função `on_press(key)` é chamada pelo observador quando o sistema informa um evento de pressionamento. Ela tenta acessar `key.char` para identificar caracteres e trata `AttributeError` quando o objeto da tecla não disponibiliza esse atributo.

O código distingue, nos ramos visíveis:

| Categoria | Tratamento observado |
| --- | --- |
| Caractere com `key.char` disponível e não nulo | Acrescenta o caractere ao arquivo |
| Espaço | Acrescenta um espaço |
| Enter | Acrescenta uma quebra de linha |
| Tab | Acrescenta um caractere de tabulação |
| Backspace | Parece gravar um espaço; em qualquer caso, não desfaz conteúdo anterior |
| Esc | Grava o marcador textual `[Esc]` |
| Tecla presente em `IGNORAR` | Não registra representação adicional |
| Outra tecla especial | Grava uma representação textual delimitada por colchetes |

**Ponto de atenção:** `except AttributeError` é um tratamento amplo dentro do bloco protegido. Para um projeto didático, vale discutir a importância de delimitar precisamente qual operação pode lançar cada exceção.

### 3.4. Escrita em arquivo (linha 16)

A instrução `open("log.txt", "a", encoding="utf-8")` utiliza:

- `log.txt`: nome relativo ao diretório de trabalho do processo.
- `a`: modo de acréscimo (*append*), que preserva o conteúdo já existente.
- `encoding="utf-8"`: codificação de texto.
- `with`: contexto que fecha o arquivo ao sair do bloco.

No código apresentado, um novo contexto de escrita é aberto a cada evento tratado. Isso simplifica o exemplo, mas também levanta discussões sobre desempenho, confiabilidade e minimização da coleta de dados.

### 3.5. Inicialização e continuidade (linhas 37 e 38)

`keyboard.Listener(on_press=on_press)` associa a função de callback aos eventos de pressionamento. O bloco `with` cuida do contexto de execução do listener. `listener.join()` aguarda o término da thread correspondente.

**Importante:** o tratamento de Esc mostrado apenas grava `[Esc]`; não contém uma instrução explícita para encerrar o listener. O trecho não apresenta um mecanismo próprio e visível de parada pelo teclado.

## 4. Fluxo lógico do protótipo

1. O programa importa a interface de teclado.
2. Define quais teclas modificadoras serão desconsideradas no registro.
3. Declara a função que recebe um evento.
4. Inicia o observador de eventos.
5. Quando um pressionamento é recebido, a função classifica a tecla.
6. O protótipo acrescenta uma representação ao arquivo local ou ignora a categoria definida.
7. A execução principal aguarda a finalização do observador.

Este fluxo descreve o comportamento visível, **não** constitui um guia para coleta não autorizada de dados de terceiros.

## 5. Achados técnicos e limitações

1. **Backspace não corrige o log:** o ramo observado usa `f.write(...)`, sem uma operação de remoção do caractere anterior. Portanto, o arquivo não reproduz fielmente o texto final digitado. O conteúdo exato entre aspas é pouco nítido na fotografia.
2. **Esc não encerra a execução:** aparece como uma anotação no arquivo, diferentemente de um comando de parada.
3. **Sem metadados temporais:** as linhas visíveis não adicionam data ou hora aos eventos.
4. **Sem política de retenção:** o código apresentado não limita tamanho, duração de uso ou prazo de exclusão do arquivo.
5. **Sem proteção especial ao arquivo:** o trecho visível não implementa criptografia ou controle de acesso ao conteúdo gravado.
6. **Sem exfiltração aparente:** as imagens não mostram transmissão por rede, envio por e-mail ou persistência automática. Isso é uma observação limitada aos trechos apresentados, não uma garantia sobre arquivos não vistos.
7. **Tratamento restrito de falhas:** não se observa tratamento específico para erros de permissão, falta de espaço em disco ou indisponibilidade do arquivo.
8. **Privacidade como requisito:** eventos globais de teclado podem incluir senhas, mensagens e dados pessoais. Por isso, não se deve coletar dados reais de outras pessoas para demonstração.

## 6. Principais aprendizados

### Python
- Organização de constantes em `set`.
- Condições `if` / `elif` / `else`.
- Uso de funções para processar eventos.
- Diferença entre um atributo existente e um atributo indisponível.
- Utilidade e limitações do tratamento por exceção.
- Manipulação de strings, caracteres de controle e codificação UTF-8.
- Abertura de arquivos em modo de acréscimo e uso de gerenciadores de contexto.

### Engenharia de software
- Separação conceitual entre captura do evento, classificação e armazenamento.
- Importância de definir mecanismo de parada e encerramento limpo.
- Necessidade de prever casos-limite (teclas especiais, digitação corrigida, falhas de I/O).
- Valor de testes controlados e documentação das limitações conhecidas.

### Segurança e ética
- *Keyloggers* são tecnologias de uso duplo e podem violar a privacidade quando utilizados sem autorização.
- Obter consentimento claro e limitar qualquer avaliação a ambiente próprio e controlado.
- Não publicar registros de digitação, credenciais, dados pessoais ou capturas de tela que exponham informações de terceiros.
- Preferir dados fictícios em exemplos e demonstrar, em aplicações futuras, controles de início, parada e descarte do material.


## 7. Possíveis melhorias educacionais

- Criar uma **simulação de eventos** com teclas fictícias, sem observar o teclado real do sistema.
- Implementar testes unitários exclusivamente para classificação de eventos simulados.
- Criar uma interface demonstrativa com aviso de consentimento e descarte automático de dados sintéticos.
- Documentar o ciclo de vida do programa e o tratamento de erros usando casos inventados.
- Comparar estratégias de logging que priorizem privacidade (*privacy by design*).

## 8. Referências

- [Documentação do `pynput`: uso de teclado e `Listener`](https://pynput.readthedocs.io/en/latest/keyboard.html)
- [Política do GitHub sobre malware e exploits ativos](https://docs.github.com/en/site-policy/acceptable-use-policies/github-active-malware-or-exploits)
- [Políticas de uso aceitável do GitHub](https://docs.github.com/pt/site-policy/acceptable-use-policies/github-acceptable-use-policies)
- [Como remover dados sensíveis de um repositório](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

---

**Aviso de uso responsável:** material destinado ao estudo de Python, eventos de entrada e práticas de segurança. O projeto não autoriza vigilância, acesso indevido ou captura de dados sem consentimento.
